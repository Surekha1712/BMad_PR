---
title: AI Security Companion
status: final
created: 2026-06-26
updated: 2026-06-26
---

# PRD: AI Security Companion

## 0. Document Purpose

This PRD defines the requirements for the AI Security Companion, a VS Code extension that provides real-time, IDE-embedded security guidance as developers write code. It is written for product managers, engineers, security stakeholders, and downstream workflow owners (UX, architecture, epics). The document uses a Glossary-anchored vocabulary (§3); all domain terms appear there first and are used verbatim throughout. Features are grouped by behavioral cluster (§4) with globally numbered, stable Functional Requirements (FR-1 through FR-N). Assumptions are tagged inline as `[ASSUMPTION: ...]` and indexed in §9.

Inputs this PRD synthesizes: AI Security Companion Blueprint (brainstorming session, 2026-06-26), Market Research (AppSec developer tooling, 2026-06-26), Domain Research (AppSec domain, OWASP/CWE/DevSecOps, 2026-06-26), and Technical Research (VS Code extension architecture, LLM APIs, GitHub/Sentinel integration, 2026-06-26). Architecture and technical-how decisions are captured in `addendum.md`, not in this document.

---

## 1. Vision

Security vulnerabilities cost organizations orders of magnitude more to fix after they reach production than at the moment they are written. Despite this well-documented cost multiplier, the developer's primary coding environment — the IDE — remains the one phase of the software development lifecycle where security feedback is absent or minimal. Pull request review tools catch issues too late; CI/CD scanners are even further removed. The AI Security Companion closes this gap.

The AI Security Companion is a VS Code extension that watches code as it is written and surfaces security vulnerabilities — with explanations, secure fixes, and severity-appropriate urgency — at the exact moment a developer can act most cheaply and effectively. It is not a surveillance tool. It is a coaching companion: low-severity issues arrive as ambient whispers that do not interrupt flow; high-severity issues prompt a deliberate pause; critical vulnerabilities require acknowledgment before code can proceed. Every interaction is designed to make the secure path easier than the insecure one.

For security teams, the companion provides the audit trail, escalation workflow, and SIEM integration that transforms individual developer findings into organizational security posture data. For engineering organizations, it is the concrete implementation of "shift-left security" — not as a policy aspiration but as a developer tool that is already running when the code is typed. The GitHub PR integration serves as a final confirmation gate, ensuring that anything missed in the IDE is caught before merge — and that the companion's learning loop receives the signal it needs to continuously improve.

---

## 2. Target User

### 2.1 Jobs To Be Done

**Developer (primary user):**
- Write code without needing to hold an AppSec knowledge base in their head
- Get specific, actionable feedback on the security risk in *this* code, not generic documentation links
- Fix vulnerabilities in seconds (accept a generated fix) rather than hours of research
- Maintain development velocity — not be interrupted constantly by low-value noise
- Build confidence that the code being committed is not creating debt for the security team
- Satisfy employer/client requirements for security review without a separate workflow step

**Security Engineer / Security Team (enterprise buyer, secondary user):**
- Know that developers are receiving security guidance without requiring security team bandwidth for every code review
- See which vulnerability classes are recurring across the codebase and plan targeted training
- Trust that critical issues cannot be silently bypassed — override decisions leave a verifiable audit trail
- Respond to escalations that the AI could not resolve autonomously, rather than reviewing all issues
- Demonstrate to auditors (SOC 2, ISO 27001, PCI-DSS) that a developer-level security control is in place
- Receive organizational security posture data in the SIEM already in use (Microsoft Sentinel)

**Engineering Manager / Team Lead (enterprise champion):**
- Reduce the security rework that derails sprint velocity and lengthens delivery timelines
- Onboard new developers to the team's security standards without manual mentoring overhead
- Show measurable improvement in security debt reduction over time

### 2.2 Non-Users (v1)

- **Non-VS Code users:** JetBrains, Neovim, Emacs, and other editors are out of scope for v1. [ASSUMPTION: VS Code represents 73%+ of the target developer population, making it the correct single-platform bet for MVP.]
- **Security researchers performing penetration testing:** The companion is a prevention tool for application developers, not a tool for security research, CTF, or offensive security work.
- **Non-developer roles:** Business analysts, project managers, and non-technical stakeholders are not direct users of the IDE extension; they access security posture data via the Sentinel dashboard only.
- **Organizations requiring on-premise deployment with no cloud connectivity whatsoever:** Local model mode (v2 roadmap) serves airgapped environments; v1 requires connectivity to the companion backend.

### 2.3 Key User Journeys

**UJ-1. Priya writes a database query and is corrected before she finishes the function.**
Priya, a mid-level backend developer at a fintech startup, is building a new user search endpoint. Authenticated in VS Code. She writes:
```js
const results = await db.query(`SELECT * FROM users WHERE email = '${req.query.email}'`);
```
Within 800ms of completing the line, a red squiggle appears. The companion whispers an inline hint: "SQL injection risk." She hovers — a panel expands: "The `email` parameter is user-controlled and is interpolated directly into the SQL string. An attacker who controls this parameter can exfiltrate your entire users table. **One-click fix available.**" She presses Ctrl+. and selects "Accept Secure Fix" (default option). The query becomes parameterized. The squiggle disappears. She never left her flow for more than 10 seconds. Realizes UJ-1.

**UJ-2. Marcus dismisses a Medium finding with a reason, and the system accepts his judgment.**
Marcus is implementing a utility function in a Node.js service. The companion flags a path traversal risk (Medium severity) on a file operation. Marcus reads the explanation, recognizes that the path comes from a trusted internal configuration file — not user input — and clicks "Dismiss." A reason dialog appears with four preset options: "Test/example code," "Not user-controlled input," "Risk accepted by security team," "Other." He selects "Not user-controlled input." The companion logs the decision to the audit trail, removes the diagnostic, and does not surface this finding again for this code location. Realizes UJ-2.

**UJ-3. Sophia attempts to dismiss a Critical finding with an insufficient reason, triggering escalation.**
Sophia is under deadline pressure. The companion flags a hardcoded AWS access key (Critical) in a configuration file she is about to commit. She clicks "Dismiss" and selects "Other," typing "temp for testing." The companion's AI evaluates the reason against the finding severity: a hardcoded production credential flagged as "temp for testing" is insufficient justification. A non-dismissable interrupt appears: "This justification does not meet the threshold for self-dismissal of a Critical finding. Your override has been escalated to the security team for review. You may commit other changes; this file is flagged pending review." The security team receives a Sentinel alert within 5 minutes. Realizes UJ-3.

**UJ-4. David, a security engineer, reviews the weekly escalation digest and closes findings.**
David, the security lead, opens his morning Sentinel dashboard. The AI Security Companion workbook shows 3 escalated overrides from the past 24 hours. Two are genuinely test code (he marks "Approved — test fixture"); one is a real hardcoded credential that was already supposed to be rotated. He creates a Jira ticket for the credential rotation, marks the finding "Requires remediation," and the developer receives a notification in VS Code. The security team's decisions feed back into the companion's learning model as training signal. Realizes UJ-4.

**UJ-5. The team lead reviews the monthly security posture report.**
Elena, an engineering manager, opens the Sentinel workbook for the AI Security Companion. She sees: top 3 vulnerability classes by frequency (SQL injection, hardcoded credentials, missing authorization), mean time to remediate by severity (Critical: 2.3 hours; High: 8.1 hours; Medium: 4.2 days), override rate by developer (anonymized), and trend lines over 3 months showing 40% reduction in unresolved High findings. She exports the PDF for the quarterly security review. Realizes UJ-5.

---

## 3. Glossary

- **Finding** — A single identified security vulnerability at a specific location in source code, including: vulnerability type, severity, CWE ID, affected code range, explanation, and (where available) a secure fix. Synonyms "issue," "alert," or "warning" are not used in this PRD.
- **Severity** — The risk classification of a Finding: Critical, High, Medium, or Low. Severity drives the UX behavior tier (Block, Interrupt, Whisper). Determined by combination of CWE severity, CVSS score, and context.
- **Whisper** — The UX treatment for Low and Medium Findings: ambient inline hint (squiggle + inline text) that does not interrupt developer focus and does not require immediate action.
- **Interrupt** — The UX treatment for High Findings: a more prominent inline panel that requires the developer to acknowledge before continuing to commit, but does not prevent saving or editing.
- **Block** — The UX treatment for Critical Findings at commit time: a pre-commit gate that prevents a git commit from completing until the Finding is either resolved (fix accepted) or dismissed via a valid Override.
- **Override** — A developer decision to dismiss a Finding without accepting the secure fix. Requires a documented reason. Subject to AI evaluation and possible escalation.
- **Override Reason** — The stated justification for an Override. Categorized (Test code, Not user-controlled input, Risk accepted, Other) and validated by the AI against the Finding's severity.
- **Escalation** — The automated forwarding of an Override to the Security Team when the AI determines the Override Reason is insufficient for the Finding's severity. Creates a Sentinel incident and prevents silent bypass.
- **Security Team** — The organizational role (security engineer, AppSec team, or designated reviewer) that receives Escalations and has authority to approve or reject Overrides.
- **Audit Trail** — The append-only log of all Findings, Override decisions, Escalations, and Security Team resolutions. Stored locally (`.companion/`) for individuals; streamed to the companion backend and Sentinel for team/enterprise tiers.
- **Secure Fix** — The AI-generated, contextually appropriate code replacement that resolves the identified Finding. Presented as a diff-visible, one-click action. The secure fix is the default action (not the dismiss action) in the companion UX.
- **Analysis Pipeline** — The two-stage processing sequence: (1) fast rule-based engine identifies candidate Findings; (2) LLM verifier confirms candidates, eliminates false positives, generates explanations and Secure Fixes.
- **Policy** — A configurable set of rules, severity overrides, exclusions, and escalation thresholds that governs the companion's behavior for a team or enterprise. Version-controlled as a YAML/JSON file alongside the codebase.
- **Session** — A single VS Code workspace session from open to close. Used as the unit for session-level metrics and telemetry.
- **Sentinel Integration** — The bidirectional data flow between the companion backend and Microsoft Sentinel: companion data flows into Sentinel as custom logs; Sentinel alert rules trigger notifications back to the Security Team.
- **SCA (Software Composition Analysis)** — The capability that identifies Findings in third-party dependencies (npm packages, PyPI packages, Maven artifacts, etc.) by matching versions against CVE databases.
- **False Positive** — A Finding reported by the companion that is not actually a security vulnerability in context. Developer feedback on false positives is a primary training signal.
- **RLHF** — Reinforcement Learning from Human Feedback. The process by which Security Team decisions on Escalations become labeled training data to improve the companion's analysis model over time.
- **Pre-commit Hook** — The git hook installed by the companion that runs a final security scan before a commit completes; surfaces Critical Findings that would be Blocked.

---

## 4. Features

### 4.1 Real-Time Vulnerability Detection

**Description:** The companion continuously analyzes code as it is written in VS Code, surfacing security Findings at the earliest possible moment — while the developer is still in context with the code. Analysis runs on a debounced trigger (firing 300–800ms after the last keystroke) using the two-stage Analysis Pipeline: a fast rule engine (≤50ms) identifies candidates; an LLM verifier (200–600ms) confirms, eliminates false positives, and enriches findings with explanations and Secure Fixes. Analysis targets the function or method currently being edited (incremental analysis), not the entire file, to minimize latency. Findings are displayed as VS Code diagnostics (squiggles) with inline text for Whisper severity and expanding panels for Interrupt/Block severity. This feature realizes UJ-1.

Detection covers: OWASP Top 10 (2021) vulnerability classes, CWE Top 25, hardcoded secrets and credentials, and vulnerable third-party dependencies (SCA). Language support in v1: JavaScript, TypeScript, Python. [ASSUMPTION: JS/TS + Python cover ~85% of the target web/API developer population.]

**Functional Requirements:**

#### FR-1: Keystroke-triggered incremental analysis

The companion analyzes the function or method containing the current cursor position after a debounce period following the last code change. Analysis does not require a file save.

**Consequences (testable):**
- After the developer stops typing for 800ms (single character edits) or 300ms (paste/large change), analysis fires on the affected function scope.
- Analysis does not fire on every individual keystroke.
- Analysis fires on changed functions only, not unchanged sibling functions in the same file.

#### FR-2: Save-triggered full-file scan

On file save, the companion runs a full-file scan (all functions, all candidate patterns, SCA check if a manifest file changed).

**Consequences (testable):**
- Saving a file with no prior incremental analysis produces all Findings for that file within 10 seconds.
- Saving `package.json`, `requirements.txt`, `pom.xml`, or `go.mod` triggers a dependency vulnerability check.

#### FR-3: OWASP Top 10 and CWE Top 25 detection

The Analysis Pipeline detects vulnerability patterns from OWASP Top 10 (2021) and CWE Top 25 for the supported languages. Tier 1 (MVP) detections: SQL injection (CWE-89), command injection (CWE-78), XSS (CWE-79), path traversal (CWE-22), insecure deserialization (CWE-502), hardcoded credentials (CWE-798), and vulnerable dependency versions (OWASP A06). Realizes UJ-1.

**Consequences (testable):**
- The companion detects a string-concatenated SQL query with user-controlled input and reports it as a Critical Finding within 1 second of the function being completed.
- The companion does not flag parameterized queries (e.g., `db.query(sql, [param])`) as SQL injection False Positives.
- Detections are language-aware: Python `cursor.execute(f"...")` and JS template literal SQL produce Findings; Django ORM `.filter(email=email)` does not.

#### FR-4: Secrets and hardcoded credential detection

The companion detects hardcoded secrets, API keys, private keys, and credentials in source code using entropy analysis and known secret pattern matching (AWS key prefixes, GitHub PAT patterns, Stripe keys, etc.).

**Consequences (testable):**
- A hardcoded string matching `AKIA[A-Z0-9]{16}` (AWS access key pattern) in any source file produces a Critical Finding within 1 second of file save.
- Strings in files matching `*.example`, `*.sample`, or containing the literal text `PLACEHOLDER`, `your-key-here`, or `TODO` are excluded from secrets findings.
- Test fixture files (`*.test.*`, `*.spec.*`, `__tests__/`) are excluded by default.

#### FR-5: Dependency vulnerability scanning (SCA)

When a package manifest is saved, the companion checks declared dependencies against CVE databases and surfaces vulnerable packages as Findings with CVSS severity.

**Consequences (testable):**
- Adding a known-vulnerable npm package to `package.json` and saving produces a Finding with: package name, installed version, vulnerable version range, CVE ID, CVSS score, and (where available) a patched version recommendation.
- SCA scan completes within 5 seconds of manifest save for a manifest with ≤200 dependencies.
- Findings are suppressed for `devDependencies` that are not deployed to production. [ASSUMPTION: devDependency scope is reliably separated in npm/pip manifests.]

#### FR-6: LLM-powered false positive reduction

The Analysis Pipeline's LLM stage evaluates rule engine candidates in context and suppresses findings where the context makes the pattern non-exploitable (e.g., user-controlled appearance but actually constant; inside test infrastructure; already sanitized upstream).

**Consequences (testable):**
- A variable named `userInput` that is set to a constant string before being passed to a database query does not produce a SQL injection Finding.
- A `path.join()` call with a user-controlled segment inside a directory that is explicitly validated against an allowlist does not produce a path traversal Finding.
- The companion's false positive rate (findings dismissed by developers with reason "Not user-controlled input") does not exceed 15% of total findings in steady state.

**Feature-specific NFRs:**
- Analysis pipeline P95 latency (from code change to diagnostic display) ≤ 1,000ms for High/Critical findings; ≤ 3,000ms for Medium/Low findings.
- LLM confidence threshold: findings with model confidence < 0.80 are suppressed and not shown to the developer.

---

### 4.2 Severity-Adaptive UX

**Description:** The companion's UX tier adapts to the Severity of each Finding, implementing a behavioral gradient from ambient (Low) to blocking (Critical). This design minimizes alert fatigue while ensuring high-risk vulnerabilities receive proportionate urgency. The developer's flow is protected for routine findings; only genuinely dangerous code requires deliberate attention. This is the product's primary UX differentiator from traditional SAST tools that surface all findings at equal visual weight. Realizes UJ-1, UJ-2, UJ-3.

**Functional Requirements:**

#### FR-7: Whisper UX for Low and Medium findings

Low and Medium Findings are displayed as VS Code diagnostics (colored squiggles) with an inline hint text visible in the gutter. They do not expand automatically, do not trigger modal dialogs, and do not interrupt typing. Realizes UJ-2.

**Consequences (testable):**
- A Medium Finding appears as a yellow squiggle and gutter icon within the latency budget.
- Hovering over the squiggle expands the Finding panel showing explanation, attack scenario, and Secure Fix.
- A developer can continue typing, saving, and committing without acknowledging a Medium Finding.

#### FR-8: Interrupt UX for High findings

High Findings trigger an inline panel that expands automatically below the affected code line, showing the explanation, attack scenario, and Secure Fix options. The panel persists until the developer takes an action (accept fix, dismiss, or collapse). The developer can still save and edit; the panel does not block the editor.

**Consequences (testable):**
- A High Finding produces an expanded inline panel (not just a squiggle) within the latency budget.
- The expanded panel shows: severity badge, vulnerability type, explanation paragraph, attack scenario, Secure Fix code diff, and three action buttons: "Accept Secure Fix" (primary/default), "Dismiss (reason required)," "Learn More."
- The developer can close the panel with Escape; the squiggle persists.
- The expanded panel reappears if the file is saved while the High Finding is unresolved.

#### FR-9: Block UX for Critical findings at commit time

Critical Findings trigger the Interrupt UX (FR-8) immediately. Additionally, the companion's pre-commit hook prevents `git commit` from completing while any unresolved Critical Finding exists in the staged files. The developer must either accept the Secure Fix or complete a valid Override before the commit proceeds. Realizes UJ-3.

**Consequences (testable):**
- Running `git commit` with staged files containing an unresolved Critical Finding produces a pre-commit hook failure with a message listing the finding and its file/line.
- The pre-commit hook exit code is non-zero, preventing the commit.
- After accepting the Secure Fix for all Critical Findings in staged files, `git commit` proceeds normally.
- After completing a valid Override (including AI evaluation and, if escalated, Security Team disposition), `git commit` proceeds with the Override logged in the Audit Trail.

#### FR-10: "Accept Secure Fix" as the default action

In all Finding interaction surfaces (inline panel, code action menu, pre-commit prompt), "Accept Secure Fix" is the default action — triggered by the VS Code quick fix shortcut (Ctrl+. / Cmd+.) with no additional selection required. Dismiss requires an additional step (reason selection).

**Consequences (testable):**
- Pressing Ctrl+. / Cmd+. when a Finding diagnostic is selected immediately applies the Secure Fix without a confirmation dialog.
- Pressing Ctrl+. / Cmd+. does not show "Dismiss" as the first option in the code action menu; "Accept Secure Fix" is always listed first and marked as preferred.
- The dismiss action requires at least one additional user interaction beyond the initial quick fix invocation.

---

### 4.3 Secure Fix Engine

**Description:** For every confirmed Finding, the companion generates a contextually appropriate Secure Fix — a code replacement that resolves the vulnerability while preserving the surrounding code style, framework patterns, and business logic. Fixes are presented as a before/after diff and applied atomically with a single action. Explanations accompany every fix, teaching the developer *why* the original code was dangerous and *why* the fix is safe. This feature is the companion's primary value delivery mechanism and the primary mechanism for keeping the developer in flow. Realizes UJ-1, UJ-2.

**Functional Requirements:**

#### FR-11: Contextual secure fix generation

The companion generates a Secure Fix for each confirmed Finding. The fix is specific to the affected code, uses the same language and framework patterns as the surrounding code, and resolves the vulnerability without changing business logic. Realizes UJ-1.

**Consequences (testable):**
- A SQL injection Finding on a raw string query produces a Secure Fix that uses the framework's parameterized query API (e.g., `db.query(sql, [params])` for node-postgres; `cursor.execute(sql, params)` for psycopg2), not a generic placeholder.
- A hardcoded credential Finding produces a Secure Fix that replaces the literal with an environment variable reference (e.g., `process.env.API_KEY`) and includes a comment noting where to set the variable.
- Secure Fixes do not introduce new syntax errors; they are valid, runnable code.

#### FR-12: Diff-visible fix preview

Before a Secure Fix is applied, the developer sees a before/after diff inline — the exact lines that will change.

**Consequences (testable):**
- The Finding panel shows the original code and the replacement code in a two-pane diff view before the developer clicks "Accept."
- The diff highlights only the changed tokens, not the entire function.
- Clicking "Accept Secure Fix" applies exactly the diff shown — no additional changes.

#### FR-13: Vulnerability explanation and attack scenario

Every Finding includes: (a) a plain-English explanation of why the code is vulnerable, (b) a concrete attack scenario describing what an attacker could do and how, and (c) a brief explanation of why the Secure Fix is safe.

**Consequences (testable):**
- The explanation references the actual variable names and function names from the developer's code, not generic placeholders.
- The attack scenario names a plausible attacker action (e.g., "An attacker who controls `req.query.email` could send `' OR 1=1--` to..."), not an abstract risk statement.
- The explanation does not use security jargon (OWASP category codes, CWE IDs) without immediately defining them in plain English.

#### FR-14: "Why this fix works" explanation

Every Secure Fix includes a brief (2–3 sentence) plain-English explanation of the security principle behind the fix — not just what changed, but why the change eliminates the vulnerability.

**Consequences (testable):**
- The "why" explanation is distinct from the "what changed" diff; it appears as a separate labeled section in the Finding panel.
- The explanation is specific to the vulnerability class: the SQL injection fix explanation mentions parameterized queries and how the database separates code from data; it does not say "this is more secure."

#### FR-15: Learning from feedback (RLHF signal capture)

Developer decisions (Accept, Dismiss with reason) and Security Team Override dispositions are captured as structured training data. This data feeds the RLHF loop: patterns of consistent dismissals with valid reasons teach the model to suppress similar findings as context-qualified false positives; Security Team "Approved as exploitable" decisions reinforce detection patterns.

**Consequences (testable):**
- Every "Accept Secure Fix" and "Dismiss with reason" decision is logged to the Audit Trail with the Finding ID, decision type, reason category, and timestamp.
- The companion backend ingests Audit Trail entries and marks them as training signal candidates.
- After N confirmed false positive dismissals of a specific pattern in a specific context (N is configurable, default 10), the system generates a suppression candidate for Security Team review. [ASSUMPTION: RLHF training pipeline is built in v2; v1 captures signal only.]

---

### 4.4 Override and Audit Workflow

**Description:** Developers must be able to make informed decisions to proceed with code the companion has flagged — but those decisions must be documented, evaluated, and traceable. The Override workflow provides structured reason capture, AI-powered justification evaluation, and automatic escalation for insufficient justifications on high-severity findings. Every Finding, Override, and Security Team decision is written to an immutable Audit Trail that serves as compliance evidence. This feature realizes the "coaching not surveillance" design principle: findings are private to the developer by default; only Overrides on Critical findings that fail AI evaluation are escalated to the Security Team. Realizes UJ-2, UJ-3, UJ-4.

**Functional Requirements:**

#### FR-16: Structured override reason capture

When a developer dismisses a Finding, they must select a reason from a categorized list before the dismissal is accepted. Reasons: "Test or example code," "Input is not user-controlled," "Risk accepted — mitigated elsewhere," "Compliance exception approved," "Other (free text required)." Realizes UJ-2.

**Consequences (testable):**
- Clicking "Dismiss" opens a dialog that cannot be bypassed without selecting a reason category or entering free text.
- "Other" requires at least 10 characters of free text before the submit button activates.
- The reason category and free text are logged to the Audit Trail alongside the Finding ID.
- A dismissed Finding's squiggle is removed from the editor immediately upon reason submission.

#### FR-17: AI evaluation of override justifications for High and Critical findings

For High and Critical Findings, the Override reason is evaluated by the AI model against the Finding's severity and vulnerability class. Justifications deemed insufficient trigger automatic Escalation. Realizes UJ-3.

**Consequences (testable):**
- Submitting an Override reason of "Other: temp for testing" for a Critical hardcoded credential Finding triggers Escalation — the commit is not unblocked.
- Submitting an Override reason of "Test or example code" for a finding within a file matching `*.test.js` is accepted without escalation.
- The AI evaluation result (accepted / insufficient / escalated) is logged to the Audit Trail with a brief explanation of the evaluation outcome.
- The developer receives immediate, specific feedback explaining why their reason was insufficient and what level of justification would be accepted.

#### FR-18: Escalation to security team

When an Override is escalated, the Security Team receives a notification (Sentinel alert + configurable email/Slack webhook). The escalated Override is queued in the companion security team dashboard. The blocked commit remains blocked until the Security Team resolves the escalation. Realizes UJ-3, UJ-4.

**Consequences (testable):**
- An escalated Override creates a Sentinel incident within 5 minutes.
- The escalation notification includes: developer (anonymized ID), repository, file path, Finding type, Override reason text, timestamp.
- The developer's pre-commit hook remains blocked until the escalation is resolved by the Security Team.
- The Security Team can resolve an escalation as: "Approved — valid exception," "Rejected — must remediate," or "Approved — with remediation ticket [link]."
- Security Team resolution unblocks the commit (Approved) or keeps it blocked with an explanation (Rejected).

#### FR-19: Immutable audit trail

All Findings, Override decisions (with reasons), Escalations, Security Team dispositions, and Secure Fix acceptances are recorded in an immutable append-only Audit Trail. The Audit Trail is the source of truth for compliance reporting.

**Consequences (testable):**
- Audit Trail entries cannot be deleted or edited via the VS Code extension UI.
- Every entry has a timestamp, session ID, developer ID (hashed), repository, and entry type.
- The local Audit Trail is stored in `.companion/` at the project root and is gitignored by default.
- For team/enterprise tiers, Audit Trail entries are additionally streamed to the companion backend and from there to Sentinel, in real time.
- Audit Trail data is exportable as JSON or CSV from the companion security team dashboard.

#### FR-20: Developer privacy by default

Individual Finding data is private to the developer. Only unresolved Critical Findings that fail Override evaluation are escalated to the Security Team. The Security Team's aggregate view shows Finding counts, types, and Override rates by anonymized developer ID — never individual Finding details for non-escalated issues. Realizes UJ-4, UJ-5.

**Consequences (testable):**
- A Medium Finding that a developer dismisses with a valid reason is never visible to the Security Team in any form.
- The Sentinel dashboard aggregates finding rates by developer using a hashed, non-reversible ID — the Security Team cannot identify which developer produced which non-escalated finding.
- Only escalated Overrides carry enough information for the Security Team to identify the code context.

---

### 4.5 GitHub PR Integration

**Description:** The GitHub PR integration acts as the companion's final confirmation layer. When a developer opens a Pull Request, the companion (deployed as a GitHub App) re-analyzes the changed files in full-file mode and posts security review comments directly on the PR diff. Critical findings trigger a failing Check Run that prevents merge until resolved. This integration catches any findings that were missed or dismissed at IDE time and ensures that the PR review stage is elevated from "first line of security defense" to "confirmation that the IDE-level companion succeeded." Realizes UJ-1 (extended to PR context).

[ASSUMPTION: Organizations using the companion have their repositories on GitHub.com or GitHub Enterprise Server.]

**Functional Requirements:**

#### FR-21: GitHub App PR analysis

When a Pull Request is opened or a new commit is pushed to a PR branch, the companion GitHub App fetches the PR diff, runs the full Analysis Pipeline on changed files, and posts findings as PR review comments.

**Consequences (testable):**
- Opening a PR triggers analysis within 2 minutes on all changed files.
- Finding comments include: severity badge, vulnerability type, explanation, attack scenario, Secure Fix code block, and a deep link to the companion IDE view.
- Finding comments are posted by the companion GitHub App bot identity, not as the developer's individual GitHub account.

#### FR-22: Critical findings block PR merge

Critical Findings from PR analysis create a failing GitHub Check Run that prevents the PR from being merged (when branch protection rules require passing checks). Non-critical findings post as comments but do not block merge.

**Consequences (testable):**
- A PR containing a Critical Finding results in a failing "AI Security Companion" check on GitHub, visible in the PR checks UI.
- Resolving all Critical Findings (either by pushing a fix commit or via an approved Override in the IDE) and pushing the resolution clears the check run to passing.
- High, Medium, and Low Findings appear as PR review comments but do not affect the check run status.

#### FR-23: PR finding deduplication

Findings that were already identified and resolved (Secure Fix accepted or valid Override completed) in the IDE are not re-reported on the PR. The companion cross-references IDE Audit Trail entries against PR findings before posting.

**Consequences (testable):**
- A SQL injection Finding that the developer fixed in the IDE before opening the PR does not appear as a PR comment.
- A Critical Finding that was dismissed via a Security-Team-approved Override does not re-appear on the PR.
- A Critical Finding dismissed with an insufficient Override reason that is still pending Security Team review does appear on the PR with a "Pending Security Team Review" label.

#### FR-24: GitHub Actions fallback mode

For teams that cannot install a GitHub App, the companion provides a GitHub Action that performs the same PR analysis via a workflow step, using an API key instead of a GitHub App installation.

**Consequences (testable):**
- Adding the companion GitHub Action to `.github/workflows/security.yml` with a valid API key triggers PR analysis on pull_request events.
- The Action produces the same Finding comments and Check Run behavior as the GitHub App mode.
- The Action fails gracefully (non-blocking, informational comment) when the companion backend is unreachable.

---

### 4.6 Enterprise Security Posture

**Description:** For team and enterprise customers, the companion provides organizational-level security visibility beyond individual developer sessions: a Microsoft Sentinel integration that streams finding data into the customer's existing SIEM; a team Policy system for consistent security rule configuration across the engineering organization; and a security team dashboard for escalation management, posture trends, and compliance reporting. These capabilities convert the companion from a developer productivity tool into an organizational security control that satisfies audit requirements. Realizes UJ-4, UJ-5.

**Functional Requirements:**

#### FR-25: Microsoft Sentinel integration

The companion backend streams Finding data (including Override decisions, Escalations, and Security Team dispositions) to the customer's Microsoft Sentinel workspace as custom log entries. A pre-built Sentinel workbook provides the companion security posture dashboard. Realizes UJ-5.

**Consequences (testable):**
- After configuring the Sentinel workspace ID and key in the companion enterprise settings, Finding data begins appearing in the Sentinel custom log table (`AISecurityCompanionFindings_CL`) within 10 minutes.
- The pre-built workbook shows: top vulnerability types (last 30 days), Override rate by severity, Escalation count, mean time to remediate, and developer activity (anonymized).
- The workbook updates within 15 minutes of new events (Sentinel ingestion SLA).
- The Sentinel integration does not transmit developer PII; developer identifiers are hashed non-reversible IDs.

#### FR-26: Team policy configuration

Security teams configure the companion's behavior (enabled vulnerability classes, severity mappings, file exclusions, escalation thresholds, approved framework-specific suppressions) via a Policy file that is version-controlled alongside the codebase.

**Consequences (testable):**
- A Policy file (`companion.policy.yaml` or `.companion/policy.yaml`) at the repository root is loaded by the companion on activation.
- Policy changes committed to the main branch take effect for all developers on their next VS Code session (within 5 minutes via policy sync).
- A Security Team member can add a suppression rule for a specific file pattern (e.g., `**/migrations/*.sql`) that removes SQL injection findings from auto-generated migration files.
- The companion companion validates the Policy file schema on load and surfaces syntax errors in the VS Code Problems panel. [ASSUMPTION: Policy-as-code is adopted as the configuration model; no GUI policy editor in v1.]

#### FR-27: Companion security team dashboard

The companion backend provides a web dashboard (distinct from Sentinel) for Security Team members to review escalated Overrides, approve or reject them, and track resolution status.

**Consequences (testable):**
- Security Team members log in to the companion dashboard with SSO (SAML or OIDC) credentials. [ASSUMPTION: Customer's IdP supports SAML 2.0 or OIDC.]
- The dashboard shows: open escalations (with Finding details, Override reason, developer ID, timestamp), resolved escalations, and escalation trend over time.
- Resolving an escalation from the dashboard (Approve / Reject) unblocks or keeps blocked the associated developer's commit within 2 minutes of the decision.
- The dashboard supports bulk resolution for similar escalations (e.g., "Approve all escalations with reason 'Test code' for files matching `*.test.*`").

#### FR-28: Aggregate coaching insights (Security Team view)

The companion surfaces aggregated, anonymized patterns — recurring vulnerability classes, teams with elevated false positive rates, and improvement trends — to support targeted security training decisions.

**Consequences (testable):**
- The Security Team dashboard shows the top 5 recurring vulnerability class/team combinations over a configurable rolling window (default: 30 days).
- Findings are never individualized down from Security Team aggregate view to individual developer identity for non-escalated findings (see FR-20).
- The insights page includes a "suggested training topics" section that maps recurring vulnerability classes to recommended resources (OWASP cheatsheets, internal training).

---

## 5. Non-Goals (Explicit)

- **The companion is not a penetration testing tool.** It does not actively probe the running application, send requests to the application, or perform any dynamic (DAST) analysis. It analyzes static source code only.
- **The companion is not a code review replacement.** It is an addition to the developer's toolkit. PR review by human engineers is encouraged and complementary.
- **The companion does not auto-commit, auto-push, or take any action on version control on the developer's behalf** beyond installing a pre-commit hook (which the developer activates explicitly).
- **The companion does not analyze binary files, compiled artifacts, or obfuscated code.** Source code only.
- **The companion does not access the internet on behalf of the developer's application.** SCA lookups go from the companion backend to public CVE databases — never from the developer's application.
- **Individual developer finding data is not accessible to managers or security teams for performance assessment.** The companion is not a developer surveillance tool. [NON-GOAL for MVP: Individual performance dashboards.]
- **The companion does not enforce security policy by preventing code from being written** — only by gating commits on Critical findings. Developers can write and save any code; only the commit step is guarded.
- **JetBrains, Neovim, and other editor support** are not in scope for v1.
- **Local/offline model deployment** (no cloud connectivity) is not in scope for v1. [NON-GOAL for MVP: Required for airgapped enterprise environments; targeted for v2.]
- **Automated ticket creation** (Jira, GitHub Issues) is not in scope for v1. [NON-GOAL for MVP: Sentinel alert rules can trigger ticket creation via Logic Apps as a workaround.]

---

## 6. MVP Scope

### 6.1 In Scope

- VS Code extension published to VS Code Marketplace
- Analysis Pipeline: Tier 1 vulnerability classes (SQL injection, command injection, XSS, path traversal, insecure deserialization, hardcoded credentials, vulnerable dependencies) in JavaScript, TypeScript, and Python
- Three UX tiers: Whisper (Low/Medium), Interrupt (High), Block (Critical at commit)
- Secure Fix generation for all Tier 1 vulnerability classes
- Plain-English explanation and attack scenario for every Finding
- Override workflow: reason selection, AI evaluation for High/Critical, Escalation
- Pre-commit hook integration (git hook installation helper)
- Local Audit Trail (`.companion/` directory, gitignored)
- GitHub App integration: PR analysis, finding comments, Critical check run
- GitHub Actions fallback mode
- Microsoft Sentinel integration (custom logs + pre-built workbook)
- Team Policy configuration via `companion.policy.yaml`
- Companion security team dashboard (web, SAML/OIDC auth)
- Three-tier product: Individual (free), Team, Enterprise
- SCA via OSV API (npm, PyPI)
- Secrets detection for known secret patterns (AWS, GitHub, Stripe, Google, common patterns)

### 6.2 Out of Scope for MVP

- **Java and Go language support** — deferred to v1.1 (within 60 days of v1.0 launch). [NOTE FOR PM: Java is important for enterprise spring boot shops; evaluate accelerating if enterprise pipeline has Java-first targets.]
- **JetBrains IDE support** — deferred to Year 2
- **Local/offline model mode** — deferred to v2; required for airgapped enterprise, government sector
- **Fine-tuned security model** — v1 uses Anthropic Claude Haiku API; fine-tuned model targeting v2
- **RLHF training pipeline** — v1 captures training signal; pipeline build deferred to v2
- **Automated Jira/GitHub Issue ticket creation** — deferred to v2
- **SAML/SSO for Individual tier** — Enterprise tier only in v1
- **Policy GUI editor** — YAML file only in v1; GUI deferred to v2
- **Full-codebase batch scan** — on-demand full-repo scan deferred to v2 (v1 is file-open and save triggered)
- **Mobile IDE support** — not applicable
- **Interprocedural taint tracking across multiple files** — v1 analyzes per-function; cross-file taint analysis deferred to v2
- **Custom rule authoring by end users** — v2; v1 supports policy suppressions only

---

## 7. Success Metrics

**Primary**

- **SM-1: Developer adoption rate** — % of VS Code users at an organization who activate the companion and log at least 1 Finding interaction per week. Target: ≥60% of installed users at 90 days. Validates FR-1, FR-7, FR-8.
- **SM-2: Secure Fix acceptance rate** — % of Findings where the developer accepts the AI-generated Secure Fix (vs. dismissing or ignoring). Target: ≥55% of High/Critical findings accepted. Validates FR-10, FR-11, FR-12.
- **SM-3: Mean time to remediate (MTTR) Critical findings** — Average time from Critical Finding detection to resolution (fix accepted or valid Override complete). Target: ≤4 hours. Validates FR-9, FR-16, FR-17.
- **SM-4: PR-level Critical escape rate** — % of PRs where the GitHub App identifies a Critical Finding that was not previously resolved at IDE time. Target: <5% of PRs at 90 days (indicator that IDE-time prevention is working). Validates FR-21, FR-22.

**Secondary**

- **SM-5: False positive rate** — % of Findings dismissed with reason "Not user-controlled input" or "Test/example code." Target: <15% of total findings. Validates FR-6.
- **SM-6: Override escalation resolution time** — Average time from Escalation creation to Security Team resolution. Target: ≤8 hours (one business day). Validates FR-18, FR-27.
- **SM-7: Vulnerability class reduction** — Month-over-month decline in SQL injection and hardcoded credential findings per 1,000 lines of committed code. Target: 20% reduction in first 3 months. Validates FR-3, FR-4, FR-13.
- **SM-8: Sentinel integration activation rate** — % of enterprise customers who activate Sentinel integration within 30 days of deployment. Target: ≥70%. Validates FR-25.

**Counter-metrics (do not optimize)**

- **SM-C1: Developer complaint rate** — % of companion sessions where the developer disables the extension or sets all findings to lowest severity via policy override. A high rate signals alert fatigue, overly aggressive defaults, or poor false positive management. Should not rise above 5%.
- **SM-C2: Override abuse rate** — % of Override reasons that are free-text "Other" with minimal justification (<20 characters). A rising rate signals that the reason UX is too easy to game. Counterbalances SM-3.
- **SM-C3: Analysis latency degradation** — P95 latency for High/Critical findings exceeding 2,000ms (2× the target budget). A deteriorating metric signals infrastructure scaling issues or LLM API degradation. Counterbalances SM-1, SM-4.

---

## 8. Open Questions

1. **Pre-commit hook installation UX:** How does the companion guide developers to install the pre-commit git hook? Automatic on extension activation (requires workspace trust), or explicit install command? Risk: friction at activation reduces SM-1.

2. **False positive tuning timeline:** How quickly can false positive rates be driven below the 15% target for the initial rule set? Is a closed beta with 20–50 developers feasible before GA to tune thresholds?

3. **Override escalation UX when commit is blocked:** If a Critical finding's escalation is pending Security Team review, what does the developer do while waiting? Can they commit other staged files? Can they continue working? The current design blocks the commit but not editing — confirm this is the right tradeoff.

4. **Competitor response timeline:** GitHub Advanced Security (GHAS) is the most likely competitor to add IDE-time analysis. What is the realistic window before GHAS adds VS Code inline diagnostics? How does this change the pricing strategy?

5. **Data residency for EU enterprise customers:** Does the companion backend need a dedicated EU region for GDPR compliance? Or is data minimization (function-level snippets, no PII) sufficient to operate from a US region for EU customers?

6. **Policy file conflict resolution:** If a developer's local `companion.policy.yaml` conflicts with a team-level policy synced from the backend, which wins? Team policy should likely override individual, but the UX for communicating this needs design.

7. **GitHub Enterprise Server (GHES) support:** The GitHub App integration targets GitHub.com. What is the scope of work for GHES support? Required for large enterprise customers with self-hosted GitHub.

8. **Sentinel integration onboarding complexity:** Azure Monitor custom logs require the customer to provide a Workspace ID and Primary Key. How complex is this setup for a developer vs. an IT admin? Should this be IT admin territory only?

---

## 9. Assumptions Index

- **§2.3 / FR-1:** VS Code covers ≥73% of the target developer population (Stack Overflow 2024 data); single-platform bet is correct for MVP.
- **§4.1 / FR-5:** `devDependency` scope in npm/pip manifests reliably identifies non-production dependencies; SCA false positive suppression for devDeps is safe.
- **§4.5 / FR-21:** Target customers have repositories on GitHub.com or GitHub Enterprise Server (not GitLab, Bitbucket, Azure DevOps). GitLab and Bitbucket integrations are v2.
- **§4.5 / FR-23:** The companion can reliably cross-reference IDE Override decisions against PR analysis findings using a combination of file path, line range, and vulnerability class.
- **§4.6 / FR-15:** RLHF training pipeline is built in v2; v1 captures training signal data without actively retraining the model.
- **§4.6 / FR-26:** Policy-as-code (YAML file) is acceptable for Security Team configuration in v1; a GUI policy editor is not required for launch customers.
- **§4.6 / FR-27:** Enterprise customers have an Identity Provider (IdP) supporting SAML 2.0 or OIDC for dashboard SSO. [If not, email/password fallback needed — adds scope.]
- **§6.1:** Java and Go language support can be added within 60 days of v1.0 GA without architectural changes to the Analysis Pipeline.

---

## Cross-Cutting NFRs

### Performance

- **NFR-P1:** Analysis pipeline P95 latency ≤ 1,000ms (High/Critical), ≤ 3,000ms (Medium/Low), measured from last keystroke event to diagnostic display in VS Code. Monitored via extension telemetry (opt-in).
- **NFR-P2:** Companion backend API response time P95 ≤ 500ms for non-LLM endpoints (policy sync, audit trail write, SCA lookup).
- **NFR-P3:** Extension activation time ≤ 2 seconds (time from VS Code file open to companion-active state).
- **NFR-P4:** The companion extension must not cause VS Code UI jank (frame drop below 60fps) during analysis. Analysis runs in the Language Server process, not the Extension Host renderer.
- **NFR-P5:** SCA scan for a manifest with ≤200 dependencies completes within 5 seconds.

### Reliability

- **NFR-R1:** Companion backend uptime ≥ 99.5% monthly (excluding scheduled maintenance windows).
- **NFR-R2:** When the companion backend is unreachable, the extension degrades gracefully: rule-based analysis continues locally (Semgrep subprocess); LLM verification is skipped; findings are shown as "Unverified" at reduced confidence. GitHub PR integration fails silently (non-blocking comment noting service unavailability).
- **NFR-R3:** LLM API provider outage: companion automatically falls back to secondary provider within 5 seconds.
- **NFR-R4:** Pre-commit hook timeout: if the companion analysis exceeds 30 seconds at commit time, the hook fails open (does not block the commit) and logs a timeout event. Developer is notified of the timeout.

### Security (of the companion itself)

- **NFR-S1:** Code sent to the LLM API is limited to function-level context (≤200 lines). Full file contents, file paths, and comments are not transmitted.
- **NFR-S2:** No developer PII is transmitted to the LLM API provider. Developer identifiers in all backend data are hashed non-reversible IDs derived from git config email SHA-256.
- **NFR-S3:** All companion-to-backend and backend-to-LLM API communication uses TLS 1.2+.
- **NFR-S4:** LLM API keys are stored in the companion backend, never in the VS Code extension or the developer's machine.
- **NFR-S5:** Rule update packages distributed to extensions are signed with the companion's code signing certificate; the extension verifies the signature before applying updates.
- **NFR-S6:** The companion extension itself is analyzed by the companion Analysis Pipeline (dogfooding) prior to each release.
- **NFR-S7:** Prompt injection via source code: the companion sanitizes code snippets before including them in LLM prompts; structured output (tool use / function calling) constrains LLM responses to the finding schema.

### Privacy

- **NFR-V1:** Individual finding data is private to the developer (see FR-20). Team/enterprise Audit Trail data is aggregated and anonymized before exposure to Security Team views.
- **NFR-V2:** Anthropic API is configured with Zero Data Retention for the companion API key; code snippets are not used for model training by Anthropic.
- **NFR-V3:** The companion backend's data retention policy is configurable per tenant (default: 2 years for compliance; minimum: 90 days).
- **NFR-V4:** A developer can request deletion of their local Audit Trail at any time via the extension command palette. Backend audit data deletion requires a Security Team or IT Admin action.

### Observability

- **NFR-O1:** Extension opt-in telemetry collects: analysis latency percentiles, finding counts by severity/type, accept/dismiss rates, false positive dismissal categories. No code content or developer PII in telemetry.
- **NFR-O2:** Backend services emit structured logs (JSON) to CloudWatch; X-Ray tracing enabled on all Lambda handlers; Sentry for error tracking.
- **NFR-O3:** Companion backend exposes a health endpoint (`/health`) that returns dependency status (LLM API reachability, database connectivity, CVE feed freshness).

---

## Constraints and Guardrails

### Safety

The companion must not create a false sense of security. All companion output surfaces include a disclosure: "AI analysis may miss vulnerabilities. The companion supplements but does not replace security testing, code review, or penetration testing." The companion must not claim findings are exhaustive.

### Privacy

Code snippets transmitted for LLM analysis are limited to function-level context (see NFR-S1, NFR-V2). The companion does not transmit to any external service: file paths, directory structures, comments, import lists beyond what is needed for language/framework detection, or variable/function names beyond the affected code segment.

### Cost

LLM API calls are the primary variable cost driver. The Analysis Pipeline is designed to minimize unnecessary LLM calls: rule engine suppresses ~70% of analysis events before LLM invocation; confidence gating suppresses low-confidence findings before display; caching (hash-based) prevents duplicate analysis of identical code segments. Cost monitoring and per-tenant usage caps are required before enterprise GA.

---

## Why Now

Three forces converge in 2026 to make the AI Security Companion the right product at the right time:

1. **Regulatory deadline pressure:** The EU Cyber Resilience Act (CRA) requires "secure coding practices" evidence from all software manufacturers selling into the EU market, with enforcement beginning 2027. Organizations are beginning compliance preparation now and need tooling that generates developer-level security evidence. The companion's Audit Trail is exactly this evidence.

2. **AI coding acceleration creates the risk it also enables the solution for:** GitHub Copilot, Cursor, and their successors are generating increasingly large volumes of code. AI-generated code reproduces vulnerability patterns from training data; the companion can catch these patterns in real time. The same AI infrastructure (LLMs, code understanding) that creates the risk provides the analysis capability to address it.

3. **Developer security tool market is still open at the IDE layer:** Snyk, Checkmarx, SonarQube, and GitHub Advanced Security all operate at the PR/CI layer. None has shipped a VS Code extension with real-time, function-level, severity-adaptive UX. The companion has a 12–18 month window to establish IDE-layer market leadership before incumbents respond.

---

## Monetization

Three tiers, structured for PLG (Product-Led Growth) motion:

| Tier | Price | Limits | Distribution |
|---|---|---|---|
| **Individual** | Free | 1 user; JS/TS/Python; community rules; local audit only; no GitHub PR integration | VS Code Marketplace |
| **Team** | $20–25/dev/month | Up to 25 users; all languages v1; GitHub App PR integration; team policy; backend audit trail; email escalation | Self-serve via marketplace or companion.io |
| **Enterprise** | $40–60/dev/month | Unlimited users; Sentinel integration; SAML SSO; SLA; dedicated support; custom policy; private deployment option | Sales-assisted; annual contract |

Freemium to paid conversion triggers: GitHub PR integration (must upgrade to Team), team Policy sync (must upgrade to Team), Sentinel integration (must upgrade to Enterprise), SSO (Enterprise only).

[ASSUMPTION: Pricing based on market research comparables: Snyk $25/dev/month Team; Semgrep $30/dev/month; GitHub Advanced Security $49/dev/month. Companion pricing positions below GHAS to capture enterprise buyers who see GHAS as expensive.]

---

## Platform

- **Primary surface:** VS Code extension (`.vsix`), distributed via VS Code Marketplace.
- **Extension engine compatibility:** VS Code 1.85.0 and above. [ASSUMPTION: VS Code 1.85+ covers ≥95% of active VS Code installations based on version adoption rates.]
- **Companion backend:** Cloud-hosted (AWS); multi-region in v2 (EU region for data residency).
- **GitHub integration:** GitHub.com (GitHub App); GitHub Enterprise Server (v2).
- **Security team dashboard:** Web application (React), accessible at `https://app.companion.io`; served from the companion backend.
- **Microsoft Sentinel:** Customer's Azure subscription; companion writes to customer's Log Analytics workspace.
- **Future platforms (not v1):** JetBrains IDEs (IntelliJ, WebStorm), Cursor, GitHub Codespaces.

---

## Integration and Dependencies

- **LLM API (Anthropic Claude):** Primary analysis provider. Claude Haiku for real-time analysis; Claude Sonnet for detailed explanations. Dependency: Anthropic API stability and pricing.
- **LLM API (OpenAI):** Fallback provider for resilience (NFR-R3).
- **Semgrep CLI:** Open-source SAST engine; invoked as subprocess from the Language Server. License: LGPL-2.1 (subprocess invocation — legal review required pre-launch).
- **Gitleaks:** Open-source secrets scanner; invoked as subprocess. License: MIT.
- **OSV API (Google):** CVE data source for SCA. Free public API; no SLA. [ASSUMPTION: OSV API availability is sufficient for v1; NVD API as fallback for SCA.]
- **GitHub Apps API:** PR analysis, review comments, Check Runs. Dependency: GitHub API stability and rate limits.
- **Microsoft Azure Monitor HTTP API:** Sentinel log ingestion. Dependency: Customer's Azure subscription and Sentinel workspace.
- **AWS (Lambda, DynamoDB, ElastiCache, SQS, Cognito):** Companion backend infrastructure.
- **Tree-sitter:** Code parsing library (Node.js binding). License: MIT.

---

## Compliance and Regulatory

- **GDPR:** Companion processes developer code (potentially containing personal data in comments or test data). Code is processed transiently for analysis; not stored beyond the Audit Trail (which contains file paths and code ranges, not code content). Privacy impact assessment required pre-EU launch. Data minimization principle applied (NFR-S1). Data Processing Agreement (DPA) with Anthropic required.
- **SOC 2 Type II:** Companion targets SOC 2 Type II certification within 12 months of GA. The companion's Audit Trail supports customers' own SOC 2 evidence collection (CC7, CC8).
- **NIST SSDF (SP 800-218):** The companion's detection of PW.7 security weaknesses directly supports customers' SSDF compliance. Companion documentation maps features to SSDF practices.
- **EU Cyber Resilience Act (CRA):** The companion's developer-facing guidance and Audit Trail satisfy CRA Article 13 "secure coding practices" evidence requirements. This is a primary enterprise sales motion.
- **PCI-DSS 4.0 Requirement 6.3:** The companion's finding detection and training integration support PCI-DSS 6.3 (identifying and managing vulnerabilities) and 6.2.4 (developer training on common software attacks).
- **ISO 27001:2022 Annex A.8.28 (Secure Coding):** The companion provides both the secure coding control and the evidence documentation required for A.8.28 compliance.

---

## Risk and Mitigations

| Risk | Likelihood | Impact | Mitigation |
|---|---|---|---|
| High false positive rate causes developer alert fatigue and abandonment | Medium | Critical | Confidence gating (≥0.80 threshold); file type exclusions; active false positive feedback loop; phased rollout of new rule classes |
| LLM generates incorrect Secure Fixes that introduce new bugs | Low | High | Secure Fix always shown as diff before apply; developer must explicitly accept; companion disclosure that fixes should be reviewed; LLM uses tool-calling schema not free-text generation |
| Competitor (GitHub/Microsoft) ships equivalent IDE feature | Medium | High | 12–18 month window is realistic; differentiation through Sentinel integration (Microsoft's own platform), enterprise Override workflow, and RLHF loop; enterprise contracts create switching cost |
| Code privacy breach via LLM API provider | Very Low | Critical | Function-level context only; DPA with Anthropic; no file paths or comments sent; local model option (v2) for highest-sensitivity environments |
| Developer disables companion to avoid pre-commit blocking | Medium | High | Blocking only applies at commit time, not editing; Block UX is only for Critical findings; Safety valve: if companion analysis times out, hook fails open (NFR-R4) |
| Security Team cannot process escalation volume at scale | Medium | Medium | AI pre-evaluation reduces escalation rate; batch resolution tools in dashboard; configurable escalation thresholds in Policy |

---

## Audit Trail / Decision Provenance

The companion's Audit Trail is both a product feature (required for enterprise compliance) and an internal architecture requirement for the RLHF learning loop.

**Audit Trail guarantees:**
- Append-only: no entry can be modified or deleted via product UI
- Tamper-evident: entries are hash-chained in the backend; out-of-sequence entries are flagged
- Complete: every Finding, Override decision, Escalation, and Security Team resolution produces an entry
- Portable: exportable as JSON or CSV; structured for import into Splunk, Elastic, or other SIEMs beyond Sentinel

**Regulatory mapping:**
- SOC 2 CC7.2 (System Monitoring): Audit Trail provides evidence of security event logging
- ISO 27001 A.8.15 (Logging): Audit Trail satisfies logging requirements for security events
- PCI-DSS 10.2 (Audit Logs): Audit Trail covers access to system components and security events

---

*PRD version: draft | Created: 2026-06-26 | Next: bmad-ux, bmad-architecture, bmad-create-epics-and-stories*
