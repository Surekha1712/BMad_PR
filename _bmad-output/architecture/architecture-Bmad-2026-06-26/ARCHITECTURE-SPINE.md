---
name: AI Security Companion
type: architecture-spine
purpose: build-substrate
altitude: feature
paradigm: hexagonal
scope: VS Code extension + analysis backend + GitHub integration + security team dashboard
status: final
created: 2026-06-26
updated: 2026-06-26
binds:
  - FR-1 through FR-28
  - NFR-P1 through NFR-O3
sources:
  - _bmad-output/prds/prd-Bmad-2026-06-26/prd.md
  - _bmad-output/prds/prd-Bmad-2026-06-26/addendum.md
  - _bmad-output/research/technical-ai-developer-security-companion-vscode-2026-06-26.md
  - _bmad-output/ux-designs/ux-Bmad-2026-06-26/DESIGN.md
  - _bmad-output/ux-designs/ux-Bmad-2026-06-26/EXPERIENCE.md
companions:
  - _bmad-output/architecture/architecture-Bmad-2026-06-26/solution-design.md
---

# Architecture Spine — AI Security Companion

## Design Paradigm

**Hexagonal (Ports and Adapters).** The security analysis domain is the core; all external systems connect through typed ports.

- **Driving adapters** (call the core): VS Code Language Server · GitHub App webhook · GitHub Actions runner · CLI batch scan
- **Driven adapters** (called by core): Anthropic/OpenAI LLM APIs · Semgrep/Gitleaks CLIs · OSV CVE API · DynamoDB · ElastiCache · SQS · Microsoft Sentinel · GitHub REST API

```
┌─────────────────── Driving adapters ───────────────────┐
│  VS Code LSP  │  GitHub App  │  GH Actions  │  CLI     │
└───────────────┬──────────────┬──────────────┬──────────┘
                │              │              │
         ┌──────▼──────────────▼──────────────▼──────┐
         │         Analysis Domain Core               │
         │  RuleEngine · LlmVerifier · AuditLogger   │
         │  OverrideEvaluator · PolicyEngine         │
         └──────┬──────────────┬──────────────┬──────┘
                │              │              │
┌───────────────▼──────────────▼──────────────▼──────────┐
│     Driven adapters                                      │
│  LlmClient  │  SemgrepRunner  │  OsvScanner  │  DynoDB │
│  GitleaksRunner  │  SentinelWriter  │  GitHubApi        │
└──────────────────────────────────────────────────────────┘
```

Layer mapping: `packages/core/` → domain · `packages/adapters/` → ports · `apps/extension/` · `apps/api/` · `apps/dashboard/` → hosts.

## Invariants & Rules

### AD-1 — Hexagonal boundary: adapters never import domain internals directly

- **Binds:** all packages and apps
- **Prevents:** two adapter implementations diverging in how they invoke the domain; circular cross-layer imports
- **Rule:** `apps/*` and `packages/adapters/*` may import from `packages/core/` only through its exported port interfaces. No direct imports of domain service implementations. Enforced via ESLint `no-restricted-imports` and package-level `exports` field.

### AD-2 — VS Code extension split: Extension Host is presentation only

- **Binds:** `apps/extension/`; FR-1 through FR-10; NFR-P4
- **Prevents:** analysis load causing VS Code UI thread jank; analysis logic duplicated across Extension Host and Language Server
- **Rule:** The Extension Host (`src/extension.ts`) registers diagnostics, code actions, and webview panels. It contains zero analysis logic. All finding computation lives in the Language Server process (`src/server/`), communicated exclusively via LSP JSON-RPC notifications and requests. No direct function calls across the process boundary.

### AD-3 — Hybrid analysis pipeline: gate order is fixed

- **Binds:** `packages/core/analysis-pipeline`; FR-1, FR-6; NFR-P1
- **Prevents:** LLM being called on rule-engine misses; rule-engine false positives surfacing directly to developer without LLM verification
- **Rule:** Pipeline stages run in this order and no other: (1) Semgrep subprocess → candidates; (2) context filter (file-type exclusions, static false-positive patterns) → filtered candidates; (3) LLM verification — called **only if** filtered candidates > 0 — → confirmed findings with confidence score; (4) confidence gate: suppress findings with score < 0.80. No stage may be bypassed except (3), which is skipped when no candidates survive (2).

### AD-4 — LLM abstraction: single interface, structured output only

- **Binds:** `packages/adapters/llm-client`; `packages/core/llm-verifier`; FR-6, FR-11, FR-13, FR-17
- **Prevents:** provider coupling in domain code; hallucinated JSON crashing the analysis pipeline; inconsistent output shapes between Anthropic and OpenAI
- **Rule:** All LLM calls go through `LlmClient` interface. The interface accepts a typed `AnalysisRequest` and returns a typed `AnalysisResponse`. Provider implementations (Anthropic, OpenAI) use tool/function-calling structured output — never free-text JSON. Automatic failover to secondary provider within 5 s on primary timeout or 5xx error. The interface never exposes provider-specific types to the domain.

### AD-5 — Code privacy boundary: function scope only leaves the machine

- **Binds:** `packages/adapters/llm-client`; `apps/api/analysis-proxy`; FR-6; NFR-S1, NFR-V2
- **Prevents:** full file or repository contents reaching LLM API providers; file paths or developer-identifying strings leaking into LLM prompts
- **Rule:** Before any code is transmitted to a cloud LLM API, the Language Server's `ContextExtractor` reduces the payload to: the containing function/method body only (≤ 200 LOC), relevant import type signatures (language-detection only), and the language ID. It strips all comments and file path references. The backend `analysis-proxy` Lambda validates that incoming snippets are ≤ 200 LOC before forwarding; it rejects and logs requests that exceed the limit.

### AD-6 — Audit trail: append-only, backend-authoritative

- **Binds:** `packages/core/audit-logger`; `apps/api/audit-service`; FR-19; NFR-S2
- **Prevents:** local audit log tampering being mistaken for the source of truth; Sentinel writes corrupting the audit record
- **Rule:** Audit entries are written as conditional DynamoDB `PutItem` with `attribute_not_exists(id)` — no overwrites. Hash chaining: each entry includes `previousHash` = SHA-256 of the previous entry's JSON. Local `.companion/findings.jsonl` is a write-through cache and a resume fallback — it is not authoritative. Sentinel is a read-only export destination and must never be the source for audit queries. The `audit-service` Lambda is the sole writer to the authoritative DynamoDB table.

### AD-7 — Multi-tenancy: tenantId is the isolation boundary at every layer

- **Binds:** `apps/api/*`; all DynamoDB tables; FR-26; NFR-S3
- **Prevents:** cross-tenant data leakage through query or Lambda context reuse
- **Rule:** Every DynamoDB table uses `tenantId` as the partition key (or composite key prefix `tenantId#entityId`). Every Lambda handler validates the JWT `tenantId` claim against the `tenantId` in the request path/body before executing any query. A request with a `tenantId` mismatch is rejected 403 before any DB operation. No query may omit the `tenantId` filter.

### AD-8 — GitHub webhook: HMAC-SHA256 verification before any processing

- **Binds:** `apps/api/github-webhook`; FR-21; NFR-S3
- **Prevents:** unauthenticated PR analysis triggers; webhook replay attacks
- **Rule:** The GitHub App webhook Lambda validates `X-Hub-Signature-256` against the raw request body using the GitHub App webhook secret before deserializing or processing the payload. Any request failing this check returns 401 and is logged without further processing. This check runs before any business logic.

### AD-9 — External CLI tools: subprocess only, never imported as libraries

- **Binds:** `packages/adapters/semgrep-runner`; `packages/adapters/gitleaks-runner`; `packages/adapters/osv-scanner`
- **Prevents:** LGPL (Semgrep) or AGPL (Trufflehog) license contamination of the extension bundle; version coupling between CLI tool releases and the extension release
- **Rule:** Semgrep, Gitleaks, and OSV Scanner are invoked via `child_process.execFile()` with a pinned binary path. They are never `import`-ed or `require`-d. The adapter owns the subprocess lifecycle (spawn, timeout, kill). CLI stdout is parsed as structured JSON (`--json` flag). CLI stderr is logged as a warning; it never crashes the analysis pipeline.

### AD-10 — Dependency direction: one-way, no reverse calls

- **Binds:** all packages and apps
- **Prevents:** circular dependencies; backend calling into the VS Code extension; dashboard bypassing the API layer

```mermaid
graph LR
    EXT[Extension Host] -->|LSP| LS[Language Server]
    LS -->|HTTPS| API[Backend API]
    GHA[GitHub App] -->|HTTPS| API
    DASH[Dashboard] -->|HTTPS| API
    API -->|invoke| LLM[LLM APIs]
    API -->|invoke| CVE[OSV/CVE API]
    API -->|invoke| GH[GitHub API]
    API -->|stream| SENT[Sentinel]
    API -->|read/write| DB[(DynamoDB)]
    API -->|cache| REDIS[(Redis)]
```

No arrow may be reversed. The backend API never initiates a connection to the VS Code extension.

### AD-11 — Incremental analysis unit: function scope, hash-keyed cache

- **Binds:** `packages/core/analysis-pipeline`; `apps/extension/src/server/`; FR-1; NFR-P1
- **Prevents:** full-file re-analysis on every keystroke; redundant LLM API calls for unchanged code
- **Rule:** The analysis unit is the smallest enclosing function or method containing the cursor position. The cache key is `SHA-256(fileUri + "#" + functionBody)`. On document change, only functions whose hash has changed since the last scan are re-analyzed. Cache TTL: 30 minutes (wall clock). Cache is in-process memory in the Language Server; it is not persisted to disk.

### AD-12 — Analysis debounce: keystroke events never trigger immediate analysis

- **Binds:** `apps/extension/src/server/scheduler`; FR-1; NFR-P1
- **Prevents:** O(keystrokes) LLM API calls; rate-limit exhaustion; developer keyboard lag
- **Rule:** `textDocument/didChange` events are debounced: 800 ms for single-character edits; 300 ms for multi-character pastes (heuristic: `contentChanges[0].text.length > 10`). The debounce timer resets on each event; only the trailing edge fires analysis. No analysis fires between events within the debounce window.

## Consistency Conventions

| Concern | Convention |
|---|---|
| **Naming — entities** | PascalCase for domain types (`Finding`, `Override`, `AuditEntry`); camelCase for fields. No synonyms for domain terms defined in the PRD Glossary (§3). |
| **Naming — files** | `kebab-case.ts` for all TypeScript source files. Test files co-located: `analysis-pipeline.test.ts` beside `analysis-pipeline.ts`. |
| **Naming — events (LSP)** | `companion/{noun}/{verb}` — e.g. `companion/finding/detected`, `companion/fix/applied`. |
| **Naming — API routes** | `/v1/{resource}/{action}` REST convention. No GraphQL in v1. |
| **IDs** | `UUID v4` for all entity IDs generated at creation time. DynamoDB composite keys: `tenantId#entityId` (hash `#` separator). |
| **Dates / timestamps** | ISO 8601 UTC strings (`2026-06-26T14:23:45.123Z`) everywhere. Never Unix epoch integers in API responses. |
| **Error shape** | `{ "error": { "code": "SNAKE_UPPER", "message": "human string", "requestId": "uuid" } }` — all Lambda responses and LSP error notifications. |
| **Severity enum** | `"critical" | "high" | "medium" | "low"` — lowercase strings. Never numeric. |
| **Developer identity** | `SHA-256(trimmed lowercase git config email)` — hex string, 64 chars. Never the raw email. |
| **State mutation** | Domain objects are immutable value types. State changes produce new objects; no in-place mutation of `Finding` or `AuditEntry` records. |
| **Config** | Extension: VS Code `workspace.getConfiguration("companion")`. Backend: AWS SSM Parameter Store (`/companion/{env}/{key}`). No `.env` files in Lambda. |
| **Auth tokens** | JWT signed by Cognito; verified by Lambda authorizer on every API Gateway route. Extension auth: short-lived API key rotated via `companion.refreshToken`. |
| **Logging** | Structured JSON logs: `{ "level", "service", "traceId", "tenantId", "message", ...fields }`. `traceId` = `X-Amzn-Trace-Id` from API Gateway; propagated to all downstream calls. No `console.log` in production code. |

## Stack

| Name | Version | Notes |
|---|---|---|
| TypeScript | 5.4+ | All packages and apps |
| Node.js | 22 LTS | Lambda runtime + Language Server |
| VS Code Engine | ^1.85.0 | Minimum supported VS Code |
| vscode-languageserver-node | ^9.0.1 | Language Server framework |
| tree-sitter | ^0.21.0 | AST parsing in Language Server |
| @anthropic-ai/sdk | ^0.27.0 | Primary LLM provider |
| Semgrep CLI | 1.x (pinned binary) | SAST rule engine; LGPL-2.1 subprocess |
| Gitleaks | 8.x (pinned binary) | Secrets detection; MIT subprocess |
| OSV Scanner | 1.x (pinned binary) | SCA; Apache 2.0 subprocess |
| Next.js | 15+ (App Router) | Security team dashboard |
| shadcn/ui | latest | Dashboard component library |
| Tailwind CSS | 3.x | Dashboard styling |
| AWS Lambda | Node.js 22 runtime | All backend compute |
| AWS DynamoDB | (managed) | Audit log, policy, config |
| AWS ElastiCache | Redis 7 Serverless | LLM response cache |
| AWS SQS | (managed) | Escalation workflow queue |
| AWS Cognito | (managed) | Dashboard auth (SAML/OIDC + JWT) |
| AWS API Gateway | REST API v2 | Backend API surface |
| AWS CDK | 2.x (TypeScript) | Infrastructure as code |

[ASSUMPTION: Anthropic SDK version 0.27.x is the latest stable at time of build; verify before pinning.]
[ASSUMPTION: tree-sitter 0.21.x grammar packages exist for JS, TS, Python, Java at these versions — confirm grammar package compatibility matrix before each language addition.]

## Structural Seed

```text
ai-security-companion/
  packages/
    core/                     # Domain — analysis, audit, policy, override evaluation
      analysis-pipeline/      # RuleEngine, LlmVerifier, ConfidenceGate, ContextExtractor
      audit-logger/           # AuditEntry creation + hash chaining (no DB calls)
      override-evaluator/     # AI justification evaluation, escalation decision
      policy-engine/          # Policy file parsing + rule application
    adapters/
      llm-client/             # LlmClient interface + Anthropic + OpenAI implementations
      semgrep-runner/         # Semgrep subprocess adapter
      gitleaks-runner/        # Gitleaks subprocess adapter
      osv-scanner/            # OSV Scanner subprocess + OSV API client
      github-api/             # Octokit wrapper: PR comments, Check Runs, webhooks
      sentinel-writer/        # Azure Monitor HTTP Data Collector client
  apps/
    extension/                # VS Code extension
      src/
        extension.ts          # Extension Host entry — diagnostics, code actions, webviews
        server/               # Language Server entry + scheduler + LSP handlers
        webviews/             # Override dialog, sidebar panel (Preact)
    api/                      # Backend Lambda functions (AWS CDK app)
      analysis-proxy/         # LLM API proxy — rate limit, cache, sanitize
      audit-service/          # Audit trail writes to DynamoDB
      escalation-service/     # SQS producer + Sentinel alert trigger
      policy-service/         # Team policy CRUD + sync endpoint
      cve-service/            # OSV API wrapper + DynamoDB cache
      github-webhook/         # GitHub App webhook handler
      dashboard-api/          # REST API for security team dashboard
      cognito-authorizer/     # JWT validation Lambda authorizer
    dashboard/                # Next.js security team dashboard
      app/                    # Next.js App Router pages
      components/             # shadcn/ui + custom dashboard components
  infra/                      # AWS CDK stacks
    stacks/
      api-stack.ts
      database-stack.ts
      auth-stack.ts
      cache-stack.ts
  .github/
    workflows/
      ci.yml
      security-companion.yml  # GitHub Actions fallback mode
```

```mermaid
C4Context
  title AI Security Companion — System Context
  Person(dev, "Developer", "Writes code in VS Code")
  Person(sec, "Security Engineer", "Reviews escalations, sets policy")
  System(companion, "AI Security Companion", "Real-time security guidance in IDE; PR gate; security posture dashboard")
  System_Ext(vscode, "VS Code", "Developer's IDE")
  System_Ext(github, "GitHub", "Source control and PR platform")
  System_Ext(anthropic, "Anthropic Claude API", "LLM code analysis")
  System_Ext(sentinel, "Microsoft Sentinel", "Customer's SIEM")
  System_Ext(osv, "OSV / NVD", "CVE databases")

  Rel(dev, companion, "Receives findings, accepts fixes, dismisses with reason", "VS Code Extension")
  Rel(sec, companion, "Reviews escalations, views posture dashboard", "Browser")
  Rel(companion, vscode, "Injects diagnostics, code actions, pre-commit hook", "VS Code Extension API / LSP")
  Rel(companion, github, "Posts PR review comments, creates Check Runs", "GitHub App API")
  Rel(companion, anthropic, "Sends code snippets for verification + fix generation", "HTTPS")
  Rel(companion, sentinel, "Streams findings and escalation events", "Azure Monitor API")
  Rel(companion, osv, "Queries CVE data for dependency scanning", "HTTPS")
  Rel(github, companion, "Sends PR opened/updated webhooks", "HTTPS webhook")
```

## Capability → Architecture Map

| Capability / FR | Lives in | Governed by |
|---|---|---|
| FR-1 Incremental analysis | `packages/core/analysis-pipeline` + `apps/extension/src/server/scheduler` | AD-3, AD-11, AD-12 |
| FR-2 Save-triggered scan | `apps/extension/src/server/` | AD-3 |
| FR-3 OWASP/CWE detection | `packages/adapters/semgrep-runner` + `packages/core/analysis-pipeline` | AD-3, AD-9 |
| FR-4 Secrets detection | `packages/adapters/gitleaks-runner` | AD-9 |
| FR-5 SCA scanning | `packages/adapters/osv-scanner` + `apps/api/cve-service` | AD-9, AD-4 |
| FR-6 LLM false positive reduction | `packages/adapters/llm-client` + `packages/core/analysis-pipeline` | AD-3, AD-4, AD-5 |
| FR-7–FR-10 Severity UX tiers | `apps/extension/src/extension.ts` (diagnostics, code actions) | AD-2 |
| FR-11–FR-14 Secure Fix engine | `packages/adapters/llm-client` + `packages/core/analysis-pipeline` | AD-4, AD-5 |
| FR-15 RLHF signal capture | `packages/core/audit-logger` + `apps/api/audit-service` | AD-6 |
| FR-16–FR-18 Override workflow | `packages/core/override-evaluator` + `apps/api/escalation-service` | AD-6, AD-7 |
| FR-19 Audit trail | `packages/core/audit-logger` + `apps/api/audit-service` | AD-6, AD-7 |
| FR-20 Developer privacy | `packages/adapters/llm-client` (ContextExtractor) | AD-5, AD-7 |
| FR-21–FR-24 GitHub PR integration | `packages/adapters/github-api` + `apps/api/github-webhook` | AD-8, AD-10 |
| FR-25 Sentinel integration | `packages/adapters/sentinel-writer` + `apps/api/audit-service` | AD-6 |
| FR-26 Team policy | `packages/core/policy-engine` + `apps/api/policy-service` | AD-7 |
| FR-27 Security team dashboard | `apps/dashboard/` + `apps/api/dashboard-api` | AD-7, AD-10 |
| FR-28 Aggregate coaching insights | `apps/api/dashboard-api` (aggregation queries) | AD-7 |

## Deferred

| Decision | Reason it can wait |
|---|---|
| Local model inference (Ollama/llama.cpp) | Enterprise v2 feature; AD-4 (LlmClient abstraction) ensures a local provider can be added without core changes |
| JetBrains adapter | AD-2 ensures Language Server is editor-agnostic; adapter is wiring only |
| Cross-file interprocedural taint analysis | Requires full AST graph across files; Language Server process memory model; deferred to v2 analysis engine upgrade |
| RLHF training pipeline (model fine-tuning) | v1 captures signal (AD-6); pipeline build is an MLOps concern outside this system's boundary |
| EU-region backend deployment | DynamoDB and Lambda are region-configurable; CDK stacks parameterized on region; deploy decision is operational |
| GitHub Enterprise Server (GHES) support | GitHub App adapter (AD-8) works against GH API v3; GHES has the same API — deployment config only |
| Policy GUI editor | YAML file + policy-service already designed; GUI is a dashboard feature, not an architecture call |
| Automated ticket creation (Jira/GitHub Issues) | Sentinel Logic Apps can bridge this externally in v1 |
| Redis persistence strategy (AOF vs RDB) | ElastiCache Serverless manages this; only matters if cache-miss rate drives LLM cost unexpectedly high |
