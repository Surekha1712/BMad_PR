---
name: AI Security Companion — Solution Design Document
type: solution-design
status: final
created: 2026-06-26
updated: 2026-06-26
---

# Solution Design Document
## AI Security Companion

---

## 1. Executive Summary

The AI Security Companion is a VS Code extension that catches security vulnerabilities as developers write code — before they leave the IDE, before they reach code review, before they hit production. It combines a Semgrep rule engine for fast pattern matching with Claude Haiku LLM verification to eliminate false positives. Severity-adaptive UX presents findings at the right volume for their risk level: subtle inline hints for low/medium, a panel interrupt for high, and a pre-commit block for critical. A security team dashboard gives AppSec engineers visibility across the organization without requiring them to read every pull request.

**Why now:** Shift-left security tooling has historically been either too noisy (SAST that generates hundreds of alerts) or too late (PR-time review after context is lost). The hybrid rule+LLM pipeline solves the noise problem. The IDE delivery solves the latency problem. Together they make real-time security guidance viable for the first time.

---

## 2. Architecture Overview

### 2.1 Design Paradigm

The system uses a **hexagonal (ports-and-adapters)** architecture. The core security analysis domain — finding detection, confidence scoring, override evaluation, audit logging — is framework-agnostic TypeScript. All external systems (VS Code, GitHub, LLM APIs, databases, Sentinel) connect through typed port interfaces.

This means:
- The analysis pipeline can be tested without VS Code, without AWS, without Anthropic
- VS Code can be replaced with JetBrains by writing a new adapter, not touching core
- LLM providers can switch without changing the domain logic
- The audit trail logic is independent of whether it writes to DynamoDB or a local file

### 2.2 Major Subsystems

| Subsystem | Description | Deployment |
|---|---|---|
| VS Code Extension | Extension Host (UI) + Language Server (analysis) | Developer's machine |
| Analysis Backend | Lambda functions: LLM proxy, audit, escalation, policy, CVE | AWS Lambda |
| Security Dashboard | Next.js web app for security team | Vercel / CloudFront |
| GitHub Integration | GitHub App (webhook + PR comments + Check Runs) | AWS Lambda |
| Data Stores | DynamoDB (audit/policy), ElastiCache Redis (LLM cache) | AWS managed |
| External Integrations | Anthropic/OpenAI LLM APIs, OSV CVE database, Microsoft Sentinel | Third-party |

### 2.3 Process Model

The VS Code extension runs two processes:

**Extension Host** (`apps/extension/src/extension.ts`) — runs on VS Code's main UI thread. Registers diagnostics (the squiggles), code actions (the lightbulb menu), webview panels (the interrupt panel and override dialog), and the status bar item. Contains zero analysis logic. Communicates with the Language Server via LSP JSON-RPC over a local pipe.

**Language Server** (`apps/extension/src/server/`) — a separate Node.js process spawned by VS Code. Owns all analysis: debounce scheduling, Tree-sitter AST parsing, Semgrep subprocess invocation, context extraction, LLM API calls via the backend proxy, confidence gating, and in-process cache. Communicates results back to the Extension Host as `companion/finding/detected` LSP notifications.

This split is non-negotiable: any compute in the Extension Host thread would cause VS Code UI lag. The Language Server can be CPU-intensive without affecting the editor experience.

---

## 3. Analysis Pipeline

### 3.1 Flow

```
textDocument/didChange
        │
        ▼
  Debounce scheduler
  (800ms keystroke / 300ms paste)
        │
        ▼
  Tree-sitter incremental parse
  → identify changed functions/methods
        │
        ▼
  Cache check: SHA-256(fileUri + "#" + functionBody)
  → hit: skip, serve cached findings
  → miss: continue
        │
        ▼
  Semgrep subprocess (pinned binary)
  --json --lang <lang> --config <rules>
  → structured candidates
        │
        ▼
  Context filter
  → exclude: test files, generated files, known FP patterns
  → zero candidates? → stop (no LLM call)
        │
        ▼
  LLM verification (only when candidates > 0)
  ContextExtractor → function body ≤200 LOC, no comments, no paths
  → Backend analysis-proxy Lambda
  → Claude Haiku (primary) / GPT-4o-mini (failover ≤5s)
  → structured AnalysisResponse via tool/function-calling
        │
        ▼
  Confidence gate (≥0.80)
  → below threshold: suppress
  → above threshold: confirmed finding
        │
        ▼
  Extension Host notification
  companion/finding/detected {severity, ruleId, message, range, confidence}
        │
        ▼
  Diagnostic registered → UX tier applied
```

### 3.2 LLM Prompt Strategy

For each candidate, the LLM receives:
- The function body (stripped of comments and path references)
- The language ID
- The Semgrep rule ID that flagged it
- A structured JSON schema for its response (via Anthropic tool-calling)

The LLM returns:
```json
{
  "isVulnerable": true,
  "confidence": 0.91,
  "severity": "high",
  "explanation": "User input flows directly into SQL query without parameterization.",
  "cweId": "CWE-89",
  "fixSuggestion": "Use parameterized queries: db.query('SELECT * FROM users WHERE id = ?', [userId])"
}
```

Structured output via tool-calling is required — never free-text JSON. This is the reliability guarantee that keeps the pipeline from crashing on hallucinated response formats.

### 3.3 Incremental Analysis Strategy

The Language Server tracks function boundaries using Tree-sitter. On each `textDocument/didChange` event (after debounce), it:
1. Computes the set of functions whose body changed since the last scan
2. Looks up each changed function's hash in the in-process cache
3. Only submits cache misses to the Semgrep + LLM pipeline

In practice, a typical keystroke edit changes one function. The analysis load is proportional to edit scope, not file size.

Cache TTL is 30 minutes. On VS Code restart, the cache is cold — first analysis of a file triggers a full scan of all functions, then cache fills.

### 3.4 Secrets Detection

Gitleaks runs as a separate subprocess pass, independent of the Semgrep pipeline. It is invoked on file save (not keystroke) to avoid the overhead on every edit. Output format: `--report-format json`. Secrets findings bypass the LLM confidence gate (secrets are binary, not probabilistic) and always surface as Critical severity.

### 3.5 SCA (Dependency Scanning)

OSV Scanner is invoked when a package manifest file changes (`package.json`, `requirements.txt`, `pom.xml`, etc.). It produces structured JSON of known CVEs. The Language Server forwards this to the backend `cve-service` Lambda which enriches with CVSS scores from DynamoDB cache (refreshed hourly from OSV API). SCA findings appear as diagnostics on the manifest file line where the vulnerable dependency is declared.

---

## 4. VS Code UX Implementation

### 4.1 Severity Tiers

| Tier | Trigger | VS Code Mechanism | Color |
|---|---|---|---|
| Whisper | Low / Medium | `vscode.DiagnosticSeverity.Warning` squiggle + gutter dot + hover card | `#EAB308` |
| Interrupt | High | Panel webview pushes open, orange border | `#F97316` |
| Block | Critical | Pre-commit hook blocks git commit + Panel webview | `#EF4444` |

### 4.2 Fix Application

When a developer accepts a secure fix:
1. Extension Host applies the `WorkspaceEdit` (replaces the flagged code range)
2. A `companion/fix/applied` LSP notification is sent to the Language Server
3. Language Server writes an audit entry via the backend `audit-service`
4. The function cache entry is invalidated (force re-scan on next change)
5. A success toast appears (green, auto-dismiss 3s)

### 4.3 Override Workflow

For Critical and High findings that the developer wants to dismiss:
1. Developer clicks "Dismiss with reason" in the interrupt panel
2. Override dialog webview opens (the override is not accepted yet)
3. Developer selects a predefined reason chip or enters custom text
4. The `override-evaluator` core service evaluates: is this reason self-dismissible?
   - "Test/example code" for a Medium finding → accepted, audit entry logged
   - "temp for testing" for a Critical credential finding → insufficient, escalated
5. If escalated: `escalation-service` Lambda puts a message on SQS, Sentinel alert fires, security team notified via dashboard
6. Pre-commit block remains until security team resolves the escalation

The privacy note in the override dialog is factually accurate: the reason text is stored in the local audit log and transmitted to the backend only on escalation.

---

## 5. Backend Architecture

### 5.1 Lambda Functions

| Lambda | Trigger | Responsibility |
|---|---|---|
| `analysis-proxy` | API Gateway POST `/v1/analysis/verify` | Sanitize code snippet (≤200 LOC validation), check Redis cache, call LLM API, cache response, return result |
| `audit-service` | API Gateway POST `/v1/audit/events` | Validate JWT + tenantId, append-only DynamoDB write with hash chain, async Sentinel forward |
| `escalation-service` | SQS message | Create escalation record, notify Sentinel, trigger dashboard alert |
| `policy-service` | API Gateway CRUD `/v1/policy` | Team policy CRUD, policy version management, sync endpoint for Language Server |
| `cve-service` | API Gateway GET `/v1/cve/{package}` | OSV API proxy with DynamoDB cache (1h TTL), CVSS enrichment |
| `github-webhook` | GitHub App webhook POST | HMAC-SHA256 verify, route PR events to analysis-proxy, write PR comments/Check Runs |
| `dashboard-api` | API Gateway GET `/v1/dashboard/*` | Aggregation queries for dashboard: open escalations, fix rates, MTTR, CVE alerts |
| `cognito-authorizer` | API Gateway Lambda authorizer | JWT validation, tenantId extraction, scope check |

### 5.2 Data Model (DynamoDB)

**AuditLog table**
- PK: `tenantId#AUDIT`
- SK: `timestamp#uuid`
- Attributes: `eventType`, `severity`, `ruleId`, `developerId` (SHA-256 hash), `action`, `previousHash`, `entryHash`
- No overwrites: conditional `attribute_not_exists(sk)` on all writes

**Policy table**
- PK: `tenantId#POLICY`
- SK: `policyVersion#timestamp`
- Attributes: `rules`, `overrideLevels`, `escalationThresholds`, `createdBy`

**EscalationQueue table**
- PK: `tenantId#ESCALATION`
- SK: `escalationId`
- Attributes: `status` (pending/resolved/approved), `findingId`, `developerId`, `reason`, `resolvedBy`, `resolvedAt`

**CVECache table**
- PK: `ecosystem#packageName`
- SK: `version`
- Attributes: `vulnerabilities`, `cvssScores`, `cachedAt`, `ttl` (DynamoDB TTL attribute)

### 5.3 Caching Strategy

**Redis (ElastiCache Serverless):**
- Key: `analysis:{SHA-256(language + ruleId + functionBodyHash)}`
- Value: serialized `AnalysisResponse`
- TTL: 1 hour
- Use case: identical code patterns across developers/repos return cached LLM responses instantly

**In-process Language Server cache:**
- Key: `{fileUri}#{SHA-256(functionBody)}`
- Value: `Finding[]`
- TTL: 30 minutes (wall clock)
- Cleared on: fix applied, cache threshold (max 500 entries LRU)

**DynamoDB CVE cache:**
- Refreshed from OSV API hourly via EventBridge scheduled Lambda
- DynamoDB TTL attribute set to `cachedAt + 3600s`

### 5.4 Rate Limiting and Cost Control

The `analysis-proxy` Lambda applies per-tenant rate limits before calling LLM APIs:
- **Haiku:** max 100 requests/minute per tenant (burst), 1000/hour sustained
- **Sonnet** (for detailed explanations): max 10 requests/minute per tenant

If the tenant exceeds the Haiku limit, the proxy returns a cached result if available, or a `429` that the Language Server handles by suppressing the current analysis cycle (not an error from the developer's perspective).

LLM cost estimate at MVP scale (50 developers, 8h/day):
- ~4 Semgrep candidates/hour per developer (after filter)
- ~1.2 LLM calls/hour per developer (most candidates filtered; cache hit rate ~60%)
- 50 × 8 × 1.2 × (cost/call) ≈ ~$15-25/day at Claude Haiku pricing

---

## 6. GitHub Integration

### 6.1 GitHub App vs GitHub Actions

**Primary: GitHub App (server-side webhook)**
- Security team installs the App at the org level once
- PR events trigger the webhook → `github-webhook` Lambda
- Lambda performs full analysis on the diff + posts inline PR comments via Octokit
- Creates a GitHub Check Run: passes if zero High/Critical, fails otherwise
- The Check Run gates merge on protected branches (configured by security team)

**Fallback: GitHub Actions (`.github/workflows/security-companion.yml`)**
- For repos without admin access to install GitHub Apps
- Developer includes the workflow file; it calls the backend `analysis-proxy` API
- Posts results as PR comments via `GITHUB_TOKEN`
- No Check Run gating in this mode (limited token permissions)

### 6.2 PR Analysis Scope

The GitHub webhook handler:
1. Extracts the PR diff (changed files + line numbers only)
2. For each changed function in the diff, runs the full Semgrep + LLM pipeline
3. Posts finding-level inline comments at the exact line numbers in the diff view
4. Creates a summary Check Run with finding count by severity
5. Writes audit entries for all PR-level findings (separate from IDE-level audit entries)

---

## 7. Microsoft Sentinel Integration

### 7.1 Data Flow

```
audit-service Lambda
        │ (async, fire-and-forget)
        ▼
sentinel-writer adapter
        │
        ▼
Azure Monitor HTTP Data Collector API
POST https://{workspaceId}.ods.opinsights.azure.com/api/logs?api-version=2016-04-01
Log-Type: CompanionSecurityEvent
        │
        ▼
Log Analytics Workspace
        │
        ▼
Sentinel KQL Workbooks (custom)
```

### 7.2 Event Schema

```json
{
  "TimeGenerated": "2026-06-26T14:23:45.123Z",
  "TenantId": "acme-corp",
  "EventType": "FINDING_DETECTED | FIX_APPLIED | OVERRIDE_SUBMITTED | ESCALATION_TRIGGERED | PR_CHECK_BLOCKED",
  "Severity": "critical | high | medium | low",
  "RuleId": "companion.sql-injection",
  "CweId": "CWE-89",
  "DeveloperId": "sha256:a3f1...",
  "Action": "accepted_fix | dismissed | escalated | pending",
  "Source": "ide | pr_review"
}
```

### 7.3 Sentinel Workbook Panels (Day-1 KQL)

| Panel | KQL Pattern |
|---|---|
| Critical findings by repo | `CompanionSecurityEvent \| where Severity == "critical" \| summarize count() by tostring(split(Source, "/")[1])` |
| Override acceptance rate | `CompanionSecurityEvent \| where EventType in ("FIX_APPLIED","OVERRIDE_SUBMITTED") \| summarize fixes=countif(Action=="accepted_fix"), overrides=countif(EventType=="OVERRIDE_SUBMITTED")` |
| Open escalations | `CompanionSecurityEvent \| where EventType == "ESCALATION_TRIGGERED" \| join kind=leftouter (CompanionSecurityEvent \| where EventType == "ESCALATION_RESOLVED") on $left.EscalationId == $right.EscalationId \| where isempty($right.EscalationId)` |
| MTTR Critical | `CompanionSecurityEvent \| where Severity == "critical" and Action == "accepted_fix" \| join (CompanionSecurityEvent \| where EventType == "FINDING_DETECTED") on RuleId \| extend mttr = datetime_diff("minute", TimeGenerated, TimeGenerated1) \| summarize avg(mttr)` |

Sentinel is one-way: the system writes events to Sentinel; it never reads from Sentinel. The dashboard reads from the backend's own DynamoDB, not from Sentinel.

---

## 8. Technology Stack Recommendation

### 8.1 Stack Table with Rationale

| Technology | Decision | Rationale |
|---|---|---|
| **TypeScript 5.4+** | Required across all packages | Single language from extension to Lambda eliminates context switching; strict mode enforced |
| **Node.js 22 LTS** | Lambda runtime + Language Server | LTS lifecycle through 2027; top-level await; improved startup performance over 20 |
| **VS Code Engine ^1.85.0** | Minimum VS Code version | 1.85 introduced stable `lm` namespace and improved webview messaging; covers >90% of active installs |
| **vscode-languageserver-node ^9.0.1** | LSP framework | Reference implementation; JSON-RPC transport built in; Node 22 compatible |
| **tree-sitter ^0.21.0** | AST parsing | Error-tolerant incremental parsing (handles mid-type incomplete code); 10-50ms parse time; official WASM build for Node |
| **Anthropic Claude Haiku** | Primary LLM (real-time) | Lowest latency in the Claude family (50-200ms); highest tokens/$ ratio; sufficient capability for binary is-vulnerable decisions |
| **Anthropic Claude Sonnet 4.6** | Secondary LLM (on-demand explanations) | Best reasoning quality for the "explain this vulnerability" use case; used only on explicit request, not in the hot path |
| **OpenAI GPT-4o-mini** | LLM failover | Different provider = independent failure domain; comparable latency to Haiku; activates automatically on Anthropic 5xx or 5s timeout |
| **Semgrep CLI (pinned binary)** | SAST rule engine | LGPL-2.1 license → subprocess only; >4000 community rules; rule language is composable; `--json` structured output |
| **Gitleaks 8.x (pinned binary)** | Secrets detection | MIT license (no contamination); fastest open-source secrets scanner; regex + entropy analysis; `--report-format json` |
| **OSV Scanner 1.x (pinned binary)** | SCA | Apache 2.0 license; Google-maintained; OSV database covers npm, PyPI, Maven, Go; `--format json` |
| **AWS Lambda (Node.js 22)** | Backend compute | Zero idle cost at MVP scale; scales to zero between CI runs; 15-min max timeout covers all use cases |
| **AWS DynamoDB** | Primary database | Single-digit ms at any scale; no server management; on-demand pricing at MVP; append-only write pattern maps perfectly to DynamoDB condition expressions |
| **AWS ElastiCache Redis Serverless** | LLM response cache | Sub-ms reads; serverless = no cluster management at MVP; reduces LLM API spend by ~60% on repeated patterns |
| **AWS SQS** | Escalation queue | At-least-once delivery guarantees; decouples the real-time override flow from the slower escalation notification pipeline |
| **AWS Cognito** | Auth | SAML/OIDC federation built-in (enterprise SSO day 1); JWT issuer for API Gateway authorizer; no auth server to operate |
| **AWS API Gateway (REST v2)** | API surface | Request validation, throttling, and WAF integration before any Lambda; HTTP APIs (v2) preferred for lower latency |
| **AWS CDK (TypeScript)** | IaC | TypeScript consistency with the rest of the project; CDK constructs provide L2/L3 abstractions for Lambda + DynamoDB + Cognito |
| **Next.js 15+ (App Router)** | Security dashboard | React Server Components reduce dashboard bundle size; App Router layouts match the sidebar nav pattern; ISR for aggregate stats |
| **shadcn/ui** | Dashboard components | Unstyled radix-ui primitives + Tailwind; matches the dark-surface design system; zero runtime JS overhead vs. MUI |
| **Tailwind CSS 3.x** | Dashboard styling | Utility-first matches the design token system; dark mode via `class` strategy |
| **Azure Monitor HTTP Data Collector API** | Sentinel integration | No Azure SDK dependency in the Lambda (single REST call); works with any Sentinel workspace regardless of Azure region |

### 8.2 Rejected Alternatives

| Alternative | Rejected because |
|---|---|
| Trufflehog (secrets) | AGPL-3.0 license would contaminate the extension bundle in commercial distribution |
| Import Semgrep as library | LGPL-2.1 requires shipping LGPL source with the extension; subprocess avoids this |
| GraphQL API | REST is simpler for the current surface (no nested queries, no subscriptions needed in v1); defer to v2 |
| MongoDB | Append-only audit log maps better to DynamoDB's conditional write model; MongoDB is operationally heavier |
| Self-hosted Redis | ElastiCache Serverless eliminates cluster sizing; only meaningful at sustained high throughput (v2 concern) |
| Vercel AI SDK | Adds abstraction we don't need; tool/function-calling structured output is better controlled via raw SDK calls |
| Local LLM inference | Higher latency, no GPU available on most developer machines, licensing complexity; deferred to v2 |

---

## 9. API and Service Interaction Flows

### 9.1 Real-Time IDE Analysis (Happy Path)

```
Developer types code
    │
    ▼ (debounce 800ms)
Language Server: textDocument/didChange handler
    │ Tree-sitter parse → function boundaries
    │ Hash changed functions → cache miss
    ▼
Language Server: SemgrepRunner.scan(functionBody, lang)
    │ execFile('semgrep', ['--json', '--lang', lang, ...])
    │ Returns: [{ruleId, range, message}]
    ▼
Language Server: ContextExtractor.extract(functionBody)
    │ Strip comments, normalize imports, validate ≤200 LOC
    ▼
Language Server → Backend API Gateway
    POST /v1/analysis/verify
    Authorization: Bearer {extension-api-key}
    {
      "tenantId": "acme-corp",
      "language": "typescript",
      "snippet": "...<function body>...",
      "candidates": [{"ruleId": "companion.sql-injection", ...}]
    }
    │
    ▼
analysis-proxy Lambda:
    │ JWT verify (Cognito authorizer)
    │ tenantId extraction
    │ Snippet ≤200 LOC validation
    │ Redis cache check: GET analysis:{hash}
    │   → cache hit: return cached response
    │   → cache miss: continue
    ▼
Anthropic Claude Haiku API
    POST /v1/messages
    {
      "model": "claude-haiku-4-5-20251001",
      "tools": [{"name": "report_analysis", "input_schema": {...}}],
      "messages": [{"role": "user", "content": "Analyze this TypeScript function..."}]
    }
    │
    ▼
analysis-proxy: parse tool_use response
    │ SET analysis:{hash} {response} EX 3600
    ▼
Language Server receives AnalysisResponse
    │ confidence ≥ 0.80? → finding confirmed
    │ confidence < 0.80? → suppress
    ▼
Extension Host: companion/finding/detected
    │ vscode.languages.createDiagnosticCollection
    │ severity → UX tier (Whisper / Interrupt / Block)
    ▼
Developer sees finding in IDE (squiggle / panel)
```

### 9.2 Fix Application Flow

```
Developer clicks "Accept Secure Fix"
    │
    ▼
Extension Host: WorkspaceEdit applied (replaces code range)
    │
    ▼
Extension Host → Language Server: companion/fix/applied
    │ {findingId, ruleId, severity, developerId}
    ▼
Language Server → Backend API Gateway
    POST /v1/audit/events
    {
      "tenantId": "acme-corp",
      "eventType": "FIX_APPLIED",
      "findingId": "uuid",
      "developerId": "sha256:a3f1...",
      "action": "accepted_fix",
      "severity": "high",
      "ruleId": "companion.sql-injection"
    }
    │
    ▼
audit-service Lambda:
    │ append-only DynamoDB write (attribute_not_exists(sk))
    │ hash-chain: previousHash = SHA-256(previous entry JSON)
    │ async: sentinel-writer.forward(event)
    ▼
Developer sees: success toast "Fix applied. Audit entry saved." (3s)
Language Server: invalidate cache for this function
```

### 9.3 Escalation Flow

```
Developer dismisses Critical finding with insufficient reason
    │
    ▼
Language Server → Backend API Gateway
    POST /v1/override/evaluate
    {
      "tenantId": "acme-corp",
      "findingId": "uuid",
      "severity": "critical",
      "reason": "temp for testing",
      "developerId": "sha256:a3f1..."
    }
    │
    ▼
override-evaluator (core domain service in Lambda):
    │ Load team policy from policy-service cache
    │ Evaluate: reason="temp for testing" for severity="critical"
    │ → insufficient (policy threshold not met)
    │ → decision: ESCALATE
    ▼
escalation-service Lambda:
    │ SQS: enqueue EscalationEvent {tenantId, findingId, developerId, reason}
    │ DynamoDB: write escalation record {status: "pending"}
    │ sentinel-writer: forward ESCALATION_TRIGGERED event
    ▼
SQS consumer (escalation-service):
    │ Dashboard API: create alert for security team
    │ (optional v2: send email/Slack via SES/webhook)
    ▼
Extension Host: shows escalation pending state
    │ "This case has been escalated. Your security team will review."
    │ Pre-commit hook blocks until escalation resolved
    ▼
Security team resolves in dashboard:
    POST /v1/escalation/{id}/resolve {"approved": true | false}
    │
    ▼
Extension Host: pulls status via polling or SSE
    │ resolved → pre-commit block lifted / finding dismissed
```

### 9.4 GitHub PR Analysis Flow

```
Developer opens / pushes to PR
    │
    ▼
GitHub sends webhook: POST {backend}/webhook/github
    Headers: X-Hub-Signature-256: sha256=...
    Body: {action: "opened"|"synchronize", pull_request: {...}}
    │
    ▼
github-webhook Lambda:
    │ HMAC-SHA256 verify (X-Hub-Signature-256 against raw body)
    │ verify fails → 401 (logged, no processing)
    │ verify passes → continue
    │ Extract PR diff via Octokit.pulls.get + .listFiles
    ▼
For each changed file in diff:
    │ Run Semgrep + LLM pipeline (same core as IDE analysis)
    │ Filter to changed line ranges only
    ▼
Octokit: POST /repos/{owner}/{repo}/pulls/{pull_number}/comments
    │ One inline comment per finding at exact diff line
    │ Format: "[Critical] SQL Injection detected. CWE-89. [View fix →]"
    ▼
Octokit: POST /repos/{owner}/{repo}/check-runs
    {
      "name": "AI Security Companion",
      "status": "completed",
      "conclusion": "success" | "failure",
      "output": {
        "title": "3 High, 0 Critical findings",
        "summary": "..."
      }
    }
    │
    ▼
audit-service: write PR_ANALYSIS_COMPLETED audit entry
```

---

## 10. MVP Architecture (Weeks 1–16)

### 10.1 What MVP Includes

**Analysis Engine (Weeks 1-4)**
- Language Server with TypeScript + Python support
- Semgrep subprocess integration (OWASP Top 10 rules for JS/TS/Python)
- Gitleaks integration (secrets detection)
- Debounce scheduler and incremental function analysis
- Confidence gate (0.80 threshold)

**VS Code Extension (Weeks 3-8)**
- Extension Host: diagnostics, code actions, Whisper UX
- Interrupt panel webview (High severity)
- Pre-commit hook (Critical severity block)
- Override dialog (reason chips + text)
- Fix application with WorkspaceEdit

**Backend (Weeks 4-10)**
- `analysis-proxy` Lambda (LLM API proxy + Redis cache)
- `audit-service` Lambda (DynamoDB append-only log)
- `escalation-service` Lambda + SQS queue
- API Gateway + Cognito JWT auth
- AWS CDK stack (api-stack + database-stack + auth-stack)

**GitHub Integration (Weeks 8-12)**
- GitHub App with webhook handler
- PR inline comments
- Check Run (pass/fail gate)
- GitHub Actions fallback workflow

**Security Dashboard (Weeks 10-16)**
- Next.js dashboard with Cognito auth
- Open escalations queue
- Fix acceptance rate metric
- Critical findings by repo
- Escalation resolution workflow

**SCA (Weeks 12-16)**
- OSV Scanner integration
- `cve-service` Lambda + CVE cache
- Manifest file diagnostics (package.json, requirements.txt)

### 10.2 MVP Infrastructure (AWS CDK Stacks)

```
api-stack:
  - API Gateway (REST v2, regional)
  - Lambda functions: analysis-proxy, audit-service, escalation-service, policy-service, cve-service, github-webhook, dashboard-api
  - SQS queue: escalation-queue (with DLQ)
  - EventBridge rule: CVE cache refresh (1h)

database-stack:
  - DynamoDB: AuditLog, Policy, EscalationQueue, CVECache (on-demand billing)
  - ElastiCache Redis Serverless

auth-stack:
  - Cognito User Pool (SAML/OIDC federation enabled)
  - Cognito API Gateway authorizer Lambda
  - GitHub App credentials in SSM Parameter Store

cdn-stack (dashboard):
  - CloudFront distribution or Vercel deploy
  - Next.js build artifacts in S3
```

### 10.3 MVP Scope Exclusions

| Feature | Reason deferred |
|---|---|
| Java, Go language support | TypeScript + Python = 85% of target market; add languages without architecture change |
| Microsoft Sentinel integration | Dashboard MVP serves immediate visibility; Sentinel is enterprise add-on |
| Local AI inference (Ollama) | No GPU on most dev machines; `LlmClient` abstraction makes adding later trivial |
| JetBrains extension | Language Server is editor-agnostic; JetBrains adapter is wiring only, not architecture |
| Full policy GUI editor | Security team can edit YAML policy files directly in MVP |
| RLHF training pipeline | Signal captured; pipeline build is post-MVP |
| Inter-procedural taint analysis | Single-function scope sufficient for OWASP Top 10 coverage; cross-file analysis is v2 |
| EU region deployment | CDK stacks are region-parameterized; EU deploy is configuration, not architecture |

---

## 11. Future-Scale Architecture (18 months+)

### 11.1 What Changes at Scale

**Multi-language expansion**
- Add Tree-sitter grammar packages for Java, Go, Rust, C#
- Add Semgrep rule packs per language
- No architecture change — `RuleEngine` is already parameterized on language

**Local AI inference (Enterprise v2)**
- Add `OllamaLlmClient` implementing `LlmClient` interface
- Configured via team policy: `llm.provider: "local" | "anthropic" | "openai"`
- Requires: Ollama server on developer machine or team server
- Zero core changes — the hexagonal boundary is the design payoff

**Inter-procedural taint analysis (v2 analysis engine)**
- Language Server builds an in-process call graph (Tree-sitter + custom resolver)
- Analysis unit expands from function → call chain
- Cache key becomes a graph hash — more complex but the incremental model still applies
- Significant compute change; may require Language Server to communicate with a persistent analysis server

**Multi-region deployment**
- CDK stacks parameterized on `AWS_REGION` and `TENANT_REGION_MAP`
- DynamoDB Global Tables for cross-region audit log replication
- API Gateway regional endpoints, CloudFront for routing
- Sentinel workspace is customer's — no change to integration

**Enterprise policy engine upgrade**
- Policy files become a versioned YAML DSL with a GUI editor in the dashboard
- Policy compilation from YAML to Semgrep rules (custom rule generation)
- `policy-service` Lambda gains a compilation step

**RLHF pipeline**
- Audit log provides the training signal (fix accepted = positive; dismissed = negative)
- S3 export from DynamoDB → SageMaker fine-tuning pipeline
- Customer-isolated fine-tuned models (enterprise tier)

**Horizontal scaling inflection points**
- API Gateway + Lambda: scales to zero / scales to millions with no config change
- DynamoDB: on-demand billing handles burst; switch to provisioned at sustained >10K WCU/day for cost optimization
- Redis: ElastiCache Serverless scales automatically; only revisit if cache miss rate drives LLM cost unexpectedly
- Language Server: the in-process analysis model holds up to ~50 open files; at larger repos, consider a persistent analysis server model (separate process, Language Server is a thin client)

### 11.2 Scale Milestone Targets

| Milestone | Trigger | Architecture response |
|---|---|---|
| 100 developers on team | Redis throughput | Monitor cache hit rate; ElastiCache Serverless auto-scales |
| 1000 developers in enterprise | DynamoDB WCU | Evaluate provisioned capacity for AuditLog table |
| 5000 developers / multi-tenant SaaS | Lambda concurrency | Pre-warm Lambda via provisioned concurrency for analysis-proxy (hot path) |
| Multi-region enterprise contract | Data residency requirement | Activate DynamoDB Global Tables + region-specific API Gateway endpoints |
| 10+ languages supported | Grammar/rule management | Build language registry service; Language Server loads grammars on demand |

---

## 12. Security Architecture

### 12.1 Trust Boundaries

```
Developer machine (untrusted user input → IDE)
    ↓ HTTPS + Extension API key (JWT)
AWS API Gateway (first trust boundary — WAF, throttling, auth)
    ↓ Only validated, sanitized requests
Lambda functions (trusted compute)
    ↓ VPC + IAM role per Lambda
DynamoDB / Redis (trusted data layer, encrypted at rest)
    ↓ Read-only one-way push
Microsoft Sentinel (external SIEM, write-only)
```

### 12.2 Secrets Management

- Extension API keys: stored in VS Code `SecretStorage` (OS keychain)
- GitHub App private key: AWS SSM Parameter Store SecureString (KMS-encrypted)
- LLM API keys: AWS SSM Parameter Store SecureString, loaded at Lambda cold start
- DynamoDB encryption: AWS KMS customer-managed key (CMK) per tenant tier
- Redis encryption: ElastiCache in-transit + at-rest encryption (AWS-managed)

### 12.3 Privacy Controls

Code privacy enforcement (AD-5) is implemented at two layers:
1. **Language Server**: `ContextExtractor` strips all comments, file paths, and normalizes imports before packaging for API call
2. **`analysis-proxy` Lambda**: validates that snippet is ≤ 200 LOC; rejects and logs violations

Developer identity (AD-7) uses irreversible SHA-256 of the git config email. The email itself never leaves the developer's machine.

---

## 13. Open Questions and Assumptions

### Assumptions requiring validation

| Tag | Assumption | Validate by |
|---|---|---|
| [ASSUMPTION-1] | Anthropic SDK 0.27.x is stable and available at build time | Pin version at build setup, verify changelog |
| [ASSUMPTION-2] | Tree-sitter 0.21.x WASM build is compatible with VS Code's Node runtime | Spike test in extension host on target VS Code versions |
| [ASSUMPTION-3] | Semgrep binary can be bundled in the VS Code VSIX package (LGPL-2.1 compliance via subprocess) | Legal review of LGPL-2.1 subprocess exception |
| [ASSUMPTION-4] | Claude Haiku response latency (P95) is ≤ 600ms for function bodies ≤ 200 LOC | Load test against API before launch |
| [ASSUMPTION-5] | 60% Redis cache hit rate estimate holds at MVP developer count | Instrument and measure; adjust TTL if below 40% |
| [ASSUMPTION-6] | ElastiCache Redis Serverless has sufficient throughput for the analysis-proxy use case without provisioned cluster sizing | Confirm in load test |
| [ASSUMPTION-7] | The Language Server's in-process LRU cache (500 entries) covers typical working set per session | Instrument cache hit/miss ratio during beta; tune size |
| [ASSUMPTION-8] | GitHub App webhook payload size stays under API Gateway's 10 MB limit for large PRs | Handle large PR diffs with pagination in github-webhook Lambda |

### Open questions

| # | Question | Owner |
|---|---|---|
| OQ-1 | What is the customer's Sentinel workspace region? Does it affect our Azure Monitor endpoint? | Sales / Customer success |
| OQ-2 | Should the pre-commit hook block on High severity as well as Critical, or only Critical in v1? | Product |
| OQ-3 | Do we support monorepo workspaces with multiple `package.json` files in SCA v1? | Engineering |
| OQ-4 | Is the developer's SHA-256 identity hash sufficient for GDPR "right to erasure" — or do we need a mapping table with a delete path? | Legal |
| OQ-5 | What is the SLA for security team escalation response? Should the pre-commit block auto-expire after N hours? | Product + Security team design partners |
