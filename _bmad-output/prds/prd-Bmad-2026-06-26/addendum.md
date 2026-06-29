---
title: AI Security Companion — PRD Addendum
type: addendum
created: 2026-06-26
updated: 2026-06-26
related_prd: prd.md
---

# PRD Addendum: AI Security Companion

This addendum captures technical depth, architectural decisions, rejected alternatives, and reference material that informs the PRD but belongs downstream (architecture, solution design, UX spec) rather than in the requirements document itself.

---

## A. Technical Architecture Decisions

### A.1 VS Code Extension Architecture: Extension + Language Server (chosen over pure Extension Host)

**Decision:** Implement the companion as a VS Code extension (Extension Host) + a separate Language Server process using the Language Server Protocol (LSP).

**Why:** Heavy analysis (Semgrep subprocess, LLM API calls, Tree-sitter parsing) will make the Language Server CPU/network-intensive. Running this in the Extension Host process risks freezing the VS Code UI. The Language Server pattern isolates analysis into a separate process — the Extension Host remains responsive regardless of analysis load.

**Future benefit:** LSP compatibility enables future JetBrains and Neovim support by reusing the Language Server with a different editor client.

**Rejected alternative:** Pure VS Code Extension (no Language Server). Simpler, but analysis workload will degrade VS Code UX at scale.

---

### A.2 Analysis Pipeline: Hybrid Rule Engine + LLM (chosen over pure LLM)

**Decision:** Stage 1 = fast rule-based engine (Semgrep subprocess + Tree-sitter AST queries), Stage 2 = LLM verification for rule engine candidates only.

**Why:** Pure LLM analysis on every keystroke event would be prohibitively expensive and latent. Rule engine suppresses ~70% of analysis events before any LLM call is made. LLM verification then runs only on high-probability candidates, bringing the false positive rate down to <15% target while keeping P95 latency under 1,000ms.

**Rejected alternatives:**
- Pure LLM (every code change): too slow, too expensive, excessive API calls
- Pure rule engine (no LLM): high false positive rate (40–60% for traditional SAST); no explanation/fix generation capability

---

### A.3 SAST Engine: Semgrep (integrated, not built)

**Decision:** Integrate the open-source Semgrep CLI as a subprocess from the Language Server, using the Semgrep community rule registry for OWASP/CWE detection patterns.

**Why:** Building a quality SAST rule engine from scratch requires 6–12 months and significant security engineering expertise. Semgrep provides 1,000+ security rules, cross-file taint analysis, and active maintenance. The companion adds value by layering LLM explanation, false positive reduction, and IDE UX on top of Semgrep's detection.

**Licensing note:** Semgrep CLI is LGPL-2.1. Subprocess invocation from the extension (not linking the library into the extension binary) is generally permissible under LGPL; legal review required before GA distribution.

**Rejected alternative:** License a commercial SAST engine (Checkmarx OEM, Fortify OEM). Expensive, complex contracts, reduces companion's competitive differentiation.

---

### A.4 Secrets Detection: Gitleaks (chosen over Trufflehog)

**Decision:** Use Gitleaks for secrets detection (MIT license) rather than Trufflehog (AGPL-3.0).

**Why:** Both provide equivalent detection quality. Trufflehog's AGPL license creates distribution complexity for a commercial VS Code extension. Gitleaks' MIT license is unambiguous for commercial distribution.

---

### A.5 Primary LLM: Anthropic Claude Haiku (for real-time analysis)

**Decision:** Claude Haiku (`claude-haiku-4-5-20251001`) for real-time analysis; Claude Sonnet (`claude-sonnet-4-6`) for on-demand detailed explanations.

**Why:** Haiku provides ~200–400ms P50 latency and ~$0.006/dev/month in API costs at typical developer analysis rates — well within the latency budget and cost model. Sonnet is invoked only when the developer explicitly requests a detailed explanation (not in the auto-analysis path).

**Fallback:** GPT-4o-mini as secondary provider for resilience (NFR-R3).

**Tool use / function calling:** Analysis prompts use Anthropic tool use (function calling) to enforce structured output schema — eliminates JSON parsing errors from free-text LLM responses.

---

### A.6 Code Parsing: Tree-sitter

**Decision:** Tree-sitter (via `node-tree-sitter` npm package) for AST-based code analysis in the Language Server.

**Why:** Tree-sitter is error-tolerant (parses incomplete/invalid code mid-edit), extremely fast at incremental re-parsing (rebuilds only changed subtrees), and supports all target languages with grammar packages. Used by GitHub, Neovim, Zed, and Helix as the industry standard for IDE-level parsing.

---

### A.7 SCA Data Source: OSV API (primary), NVD API (fallback)

**Decision:** OSV (Open Source Vulnerabilities) as primary CVE data source for SCA, NVD as fallback.

**Why:** OSV API is free, no rate limits for reasonable usage, covers npm/PyPI/Maven/Go/RubyGems/Hex, and updates within hours of disclosure. NVD has 24–48h lag and stricter API rate limits. OSV Scanner (Google, Apache 2.0) wraps the API for local scanning.

---

### A.8 GitHub Integration: GitHub App (primary), GitHub Actions (fallback)

**Decision:** GitHub App as the primary integration mode; GitHub Actions workflow as a no-GitHub-App-required fallback.

**Why:** GitHub Apps have independent bot identity (review comments appear as "AI Security Companion [bot]"), granular repository permissions, and GitHub Enterprise Server compatibility. GitHub Actions is simpler to set up (no admin approval required) and serves as a top-of-funnel adoption mechanism for smaller teams.

---

### A.9 Backend Infrastructure: Serverless-First (AWS Lambda + DynamoDB)

**Decision:** AWS Lambda for all backend functions; DynamoDB for audit logs; RDS Aurora Serverless for policy/config data; Redis (ElastiCache) for LLM response caching.

**Why:** Serverless minimizes operational overhead for the MVP. Lambda scales to zero between events; DynamoDB handles write-heavy audit log workloads without capacity planning. Cost is pay-per-invocation rather than always-on infrastructure.

**IaC:** AWS CDK in TypeScript (consistent language with the extension and backend).

---

## B. Personas (Reference, Not PRD Content)

Personas inform the UX design; they are not requirements. They live here for the UX designer's reference.

### B.1 Priya — "The Productive Developer"

- **Role:** Mid-level backend developer (2–5 years)
- **Organization:** 20–200 person SaaS startup or SME
- **Language stack:** JavaScript/TypeScript + Node.js, occasionally Python
- **Security knowledge:** Aware of SQL injection and XSS from college; has not thought deeply about AppSec; trusts the framework to handle most things
- **Attitude to security tools:** Previous experience with tools that flood warnings; trained to ignore; skeptical of new security tools
- **What she wants from the companion:** Tell me only when it matters; don't slow me down; make the fix obvious
- **Primary journey:** UJ-1

### B.2 Marcus — "The Security-Aware Senior"

- **Role:** Senior developer or tech lead (8+ years)
- **Organization:** Mid-size to large enterprise; regulated industry
- **Language stack:** Java, Python, Go
- **Security knowledge:** Has attended security training; knows OWASP Top 10; occasionally leads threat modeling sessions
- **Attitude to security tools:** Accepts that security tooling is part of professional practice; frustrated by false positives that waste his time
- **What he wants from the companion:** High precision; explain the *why* not just the *what*; respect my judgment when I dismiss something
- **Primary journey:** UJ-2

### B.3 David — "The Security Engineer"

- **Role:** AppSec engineer or Security Lead
- **Organization:** Enterprise with 50–5,000 developers
- **Tooling context:** Manages SAST policy, runs penetration tests, reviews escalations, responds to incidents; uses Microsoft Sentinel for SIEM
- **Attitude to security tools:** Deeply familiar; cares about signal-to-noise ratio; wants visibility without babysitting individual developers
- **What he wants from the companion:** Escalate only what I need to see; give me the org-level view; make compliance evidence easy to pull
- **Primary journey:** UJ-4, UJ-5

---

## C. Architectural Decisions: Data Flow

### C.1 Minimal Code Context (privacy implementation)

What is sent to the LLM API per analysis call:
- Containing function/method (≤200 lines of code)
- Relevant import statements (language/framework detection)
- Language ID

What is NOT sent:
- Full file contents
- File path or file name
- Code comments
- Import aliases
- Variable names from outside the function scope
- Developer identity

### C.2 Audit Trail Entry Structure

```json
{
  "id": "uuid-v4",
  "timestamp": "ISO-8601",
  "sessionId": "uuid-v4",
  "tenantId": "sha256-hash-of-org-id",
  "developerId": "sha256-hash-of-git-email",
  "repository": "github.com/org/repo",
  "filePath": "relative/path/from/repo/root.ext",
  "commitSha": "current-HEAD-sha-at-time-of-finding",
  "finding": {
    "id": "uuid-v4",
    "vulnerabilityType": "SQL Injection",
    "cweId": "CWE-89",
    "owaspCategory": "A03:2021",
    "severity": "critical",
    "confidence": 0.92,
    "affectedLineStart": 15,
    "affectedLineEnd": 17
  },
  "status": "detected | fixed | dismissed | escalated | escalation_approved | escalation_rejected",
  "override": {
    "reason_category": "test_code | not_user_controlled | risk_accepted | compliance_exception | other",
    "reason_text": "free text if other",
    "ai_evaluation": "accepted | insufficient | escalated",
    "escalation_id": "uuid or null"
  }
}
```

---

## D. Rejected Product Directions

### D.1 PR-Only Review Tool (original concept)

**Rejected in brainstorming session (2026-06-26).**

The original product concept was a GitHub PR security review tool — similar to existing tools like CodeQL PR analysis and Snyk PR checks. This was abandoned because:
- The market is crowded (GHAS, Snyk, Semgrep, Checkmarx all do PR-level scanning)
- The cost-of-fix multiplier strongly favors earlier intervention (PR review is 3–10× more expensive than IDE time)
- The differentiated opportunity is the IDE layer — no incumbent has shipped a quality VS Code extension with severity-adaptive UX

PR integration was retained as the *final confirmation gate* in the companion's model, not the primary intervention point.

### D.2 Surveillance / Developer Performance Tracking

**Rejected explicitly in brainstorming session.**

Any design that surfaces individual developer finding rates to managers was rejected as contrary to the "coaching not surveillance" design principle. This would:
- Cause developers to suppress companion alerts to avoid visible metrics
- Create a chilling effect on honest Override reasoning
- Undermine the psychological safety needed for learning

The companion's team view is aggregate and anonymized. Individual data is never surfaced upward.

### D.3 Blocking All High Findings at Commit Time

**Rejected in brainstorming session.**

Initially considered blocking all High and Critical findings at commit. Rejected because:
- High false positive rates at High severity would create unacceptable friction
- Developers would disable the companion
- Only Critical findings have a sufficiently high signal-to-noise ratio to justify blocking

High findings get the Interrupt UX (prominent panel) but not the Block (pre-commit gate). This balances security urgency with developer autonomy.

---

## E. Technology Stack Summary

| Component | Technology | License |
|---|---|---|
| Extension language | TypeScript | — |
| Language Server | vscode-languageserver-node | MIT |
| Code parsing | Tree-sitter + grammars | MIT |
| Rule engine | Semgrep CLI (subprocess) | LGPL-2.1 |
| Secrets scanner | Gitleaks (subprocess) | MIT |
| SCA | OSV Scanner + OSV API | Apache 2.0 / Free |
| LLM primary | Anthropic Claude (Haiku/Sonnet) | Commercial |
| LLM fallback | OpenAI GPT-4o-mini | Commercial |
| GitHub integration | @octokit/app, @octokit/rest | MIT |
| Backend runtime | Node.js 22 on AWS Lambda | — |
| Database (audit) | AWS DynamoDB | — |
| Database (config) | AWS RDS Aurora Serverless (PostgreSQL) | — |
| Cache | AWS ElastiCache (Redis) | — |
| Auth | AWS Cognito | — |
| Queue | AWS SQS | — |
| IaC | AWS CDK (TypeScript) | Apache 2.0 |
| Error tracking | Sentry | Commercial |
| Security team dashboard | React + TypeScript | MIT |

---

*Addendum version: 1.0 | Created: 2026-06-26*
