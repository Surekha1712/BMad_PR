---
name: AI Security Companion
status: final
created: 2026-06-26
updated: 2026-06-26
sources:
  - _bmad-output/prds/prd-Bmad-2026-06-26/prd.md
  - _bmad-output/prds/prd-Bmad-2026-06-26/addendum.md
---

# AI Security Companion — Experience Spine

> DESIGN.md is the visual identity reference. Color, type, shape, and component visual specs are defined there. This spine defines information architecture, behavior, states, interactions, and key flows.

## Foundation

**Two distinct surfaces; one coherent product.**

The AI Security Companion ships as two surfaces that must feel like the same product when encountered side-by-side:

1. **VS Code Extension** — the developer's primary surface. Lives inside VS Code. Uses VS Code's native UI conventions (`--vscode-*` tokens, native diagnostic API, webview panels for rich UI). Interaction paradigm: keyboard-first, editor-adjacent, minimal footprint. The extension installs itself as an ambient presence that becomes more visible as finding severity increases.

2. **Security Team Dashboard** — the security team's browser-based surface. Full design control. Built on shadcn/ui on Next.js + Tailwind, dark theme (`DESIGN.md` tokens override shadcn defaults). Interaction paradigm: data-dense but scannable; keyboard shortcuts for power users; escalation workflow drives the primary interaction loop.

**Shared constraints:**
- Dark-first in both surfaces (see `DESIGN.md`)
- The companion's emotional register is always "knowledgeable teammate, not auditor" — copy, state labels, and empty states must reflect this
- The secure action is always the easiest action; friction is by design on dismiss, not on fix

## Information Architecture

### VS Code Extension

| Surface | Trigger | Purpose |
|---|---|---|
| Inline diagnostic (Whisper) | Analysis detects Low/Medium finding | Ambient hint; squiggle + gutter dot + inline text; no panel |
| Finding panel (Interrupt) | Analysis detects High finding | Inline card below affected code; explanation, diff, action buttons |
| Finding panel (Block) | Analysis detects Critical finding | Same as Interrupt panel, red border, pinned until resolved |
| Companion sidebar | Click companion icon in Activity Bar | Session summary: open findings count by severity, accept/dismiss stats, last scan time |
| Override dialog | Developer clicks "Dismiss" on High or Critical finding | Modal-style webview overlay: reason capture, privacy note, submit |
| Pre-commit prompt | `git commit` with unresolved Critical findings | Terminal / VS Code SCM panel: blocked commit message, list of Critical findings, deep link to fix |
| Settings panel | Via VS Code settings or companion sidebar gear icon | API key, analysis mode (cloud/local), escalation preferences, policy file path |

Navigation within the extension is surface-triggered (not a navigation menu). The developer never navigates *to* a finding — findings come to the developer in the editor context.

### Security Team Dashboard

| Surface | Reached from | Purpose |
|---|---|---|
| Overview / Home | App open | Security posture score, top-level metric cards, activity feed |
| Escalation Queue | Sidebar nav / keyboard `g e` | Open, pending, and resolved escalations; primary action surface |
| Escalation detail | Click/expand escalation row | Full finding, developer ID, override reason, Security Team action |
| Vulnerability Trends | Sidebar nav / `g v` | Time-series charts: finding counts by class, severity distribution over time |
| CVE Alerts | Sidebar nav / `g c` | Newly disclosed CVEs affecting team dependencies; acknowledgment queue |
| Developer Insights | Sidebar nav / `g d` | Aggregated and anonymized: accept rate, false positive rate, MTTR by developer cohort |
| Policy | Sidebar nav / `g p` | Policy file viewer + syntax validator; link to git-managed policy file |
| Audit Trail | Sidebar nav / `g a` | Full audit log: filterable, exportable (JSON/CSV) |
| Settings | Avatar menu | Org settings, Sentinel integration, team members, notification preferences |

Sidebar navigation uses Linear-style vim keybindings (`g e`, `g v`, etc.). `⌘K` / `Ctrl+K` opens a command palette across all dashboard surfaces. Modal dialogs stack one level deep only.

→ Composition references: `mockups/extension-interrupt-panel.html`, `mockups/extension-override-dialog.html`, `mockups/dashboard-overview.html`, `mockups/dashboard-escalation-queue.html`. Spine wins on conflict.

## Voice and Tone

Microcopy. Brand voice lives in `DESIGN.md.Brand & Style`.

| Context | Do | Don't |
|---|---|---|
| Whisper inline hint | `· SQL injection risk` | `⚠️ Warning: This code has a SQL injection vulnerability` |
| Interrupt panel title | `SQL Injection — High Risk` | `HIGH SEVERITY SECURITY VIOLATION DETECTED` |
| Block panel title | `Hardcoded credential — Critical` | `CRITICAL ERROR: Do not commit this code` |
| Fix confirmation | `✓ Secure fix applied` | `The security fix was successfully applied to your code` |
| Pre-commit blocked | `1 critical finding is blocking this commit. Fix or override to proceed.` | `Error: Commit rejected due to security policy violations.` |
| Override dialog intro | `This finding is critical. A reason is required before dismissing.` | `You are about to violate security policy. Please explain yourself.` |
| Override dialog privacy note | `Your reason is stored locally. It's shared with the security team only if this case is escalated.` | `Note: All override reasons are monitored by security.` |
| Escalation notification (security team) | `Developer dismissed a Critical finding. Their reason needs review.` | `SECURITY ALERT: Unauthorized override attempt detected` |
| Empty escalation queue | `No open escalations. The team is on track.` | `No data found.` |
| Dashboard metric trend (positive) | `↓ 18% fewer critical findings this month` | `Metrics improved` |
| Dashboard metric trend (negative) | `↑ 3 more Critical findings than last month` | `REGRESSION DETECTED` |
| Finding explanation opening | `The \`email\` parameter flows directly into this query without sanitization.` | `This code contains a CWE-89 vulnerability as defined by OWASP A03:2021.` |

**Jargon rule:** CWE IDs, OWASP category codes, and CVSS scores may appear in the UI, but never as the *first* thing — plain English always leads, technical identifiers follow in smaller text.

## Component Patterns

Behavioral. Visual specs live in `DESIGN.md.Components`.

### VS Code Extension

| Component | Behavioral rules |
|---|---|
| **Inline Whisper diagnostic** | Renders within 1,000ms of code change. Single line only — never wraps. Clicking the squiggle opens the Finding panel (same behavior as hovering). Does not auto-open; does not require acknowledgment. Dismissed by fixing the code; no explicit dismiss for Whisper tier. |
| **Interrupt finding panel** | Expands below the affected code line, pushes content down (does not overlay). Keyboard: `Escape` collapses to squiggle; `Tab` moves focus to "Accept Secure Fix" button; `Enter` accepts. Stays open on file save. Collapsed state is the squiggle; expanded state is the panel — toggle by clicking the squiggle or pressing the VS Code quick fix shortcut (`Ctrl+.` / `Cmd+.`). |
| **Block finding panel** | Same as Interrupt, but cannot be collapsed. Stays pinned until resolved (fix accepted or override submitted). The "Accept Secure Fix" button label reads "Fix & Unblock Commit." If multiple Critical findings exist: all are shown in a stacked list in the Finding panel; each has its own accept/dismiss button. |
| **Accept Secure Fix button** | Always the first / top / default action. Keyboard shortcut `Ctrl+.` / `Cmd+.` triggers it immediately (no secondary selection step). Clicking applies the fix atomically — one operation, undo-able with `Ctrl+Z`. Shows diff preview before applying only if the developer hovers over the button for >1 second (progressive disclosure). |
| **Fix confirmation** | Toast appears at the bottom of the Finding panel immediately after fix application. Text: `✓ Secure fix applied`. Auto-dismisses after 2,500ms. Not shown in the VS Code notification center; local to the panel. |
| **Override dialog** | Triggered only by clicking "Dismiss" on High or Critical findings. Opens as a webview overlay in the companion sidebar (not a VS Code `showInputBox`). Four reason category chips (selecting one is required). "Other" chip expands a free-text area (min 10 characters to enable Submit). Submit button activates only when a reason is selected. Privacy note is always visible, above the action buttons. |
| **Companion sidebar** | Accessible via the Activity Bar icon. Shows: scan status (active / paused / last scan time), finding counts by severity tier for the current file and session, accept/dismiss ratio for the session. No per-finding list in the sidebar (findings live in the editor); sidebar is a summary only. |
| **Pre-commit block** | Triggered by git pre-commit hook. Writes to terminal: a structured message listing each Critical finding (file:line, finding type) with a VS Code deep link (`vscode://...`). Does not open a VS Code UI dialog — the terminal is the right surface for pre-commit output. Message closes with: `Run 'companion fix' or open each finding in VS Code to proceed.` |

### Security Team Dashboard

| Component | Behavioral rules |
|---|---|
| **Metric card** | Static display; click navigates to the relevant detail surface (click "Critical open findings: 4" → navigates to Escalation Queue filtered to Critical). No inline charts in v1 — number + trend text (see `DESIGN.md.Components.metric-card`). |
| **Escalation row** | Clicking anywhere on the row expands an inline drawer below the row (does not navigate to a new page). Drawer shows: full finding, developer anonymized ID, override reason, timestamp, and two action buttons ("Approve exception" / "Reject — must remediate"). Keyboard: `Enter` expands, `Escape` collapses, `a` approves, `r` rejects when row is focused. |
| **Bulk action toolbar** | Appears above the table when ≥1 row is selected (checkbox at left of each row). Actions: "Approve selected," "Reject selected," "Export." Disappears when selection is cleared. |
| **CVE alert row** | Shows: package name, affected versions, CVE ID, CVSS score, severity badge, acknowledgment status. "Acknowledge" button marks it as seen by the security team; does not auto-remediate. "Details" link goes to the CVE entry on osv.dev. |
| **Command palette** (`⌘K`) | Global across all dashboard surfaces. Searches: escalation IDs, developer IDs, finding types, CVE IDs, navigation commands. Results update as you type. `Enter` fires the highlighted result. `Escape` closes. |
| **Trend chart** | Time-series line chart (Vulnerability Trends surface). X-axis: time (last 30 / 90 / 365 days, selectable). Y-axis: finding count. Line per vulnerability class (toggle visibility). Hover shows tooltip: date, count, class. No interactions beyond hover and class toggle. |

## State Patterns

### VS Code Extension

| State | Surface | Treatment |
|---|---|---|
| Analysis in progress | Editor | A subtle spinning indicator in the VS Code status bar (`$(sync~spin) Scanning…`); no loading skeleton in the editor itself. |
| Analysis complete, no findings | Editor | Status bar: `$(shield) Secure`. No in-editor feedback. Silent is the default when clean. |
| Analysis complete, findings exist | Editor | Squiggles and gutter icons appear immediately. Status bar: `$(shield) 2 findings`. |
| Backend unreachable | Editor + sidebar | Rule-based analysis continues; LLM verification skipped. Status bar: `$(warning) Cloud analysis offline — local scan only`. Findings display as "Unverified" with a `?` badge replacing the severity badge. |
| LLM confidence below threshold | Finding panel | Finding is suppressed — not shown. Never surfaces a low-confidence finding to the developer. |
| File is in excluded path | Editor | No analysis runs; no status bar indication. Excluded paths are silent. |
| Fix applied | Editor | Code replaces instantly. Finding panel shows fix toast. Squiggle disappears. |
| Override submitted (accepted) | Editor | Overlay closes. Squiggle disappears. Audit trail entry written silently. |
| Override submitted (escalated) | Editor | Overlay closes. Squiggle changes to a `$(clock)` pending icon — finding is still flagged but unblocked. Status bar: `$(bell) Escalation pending review`. Pre-commit is unblocked for this finding. |
| Security Team rejects override | Editor | VS Code notification (information tier): *"Your override for [finding type] in [file] was rejected. Remediation required."* The finding squiggle returns as Block tier. |
| Pre-commit blocked | Terminal (git) | Structured text output listing Critical findings with file:line and deep links. Exit code non-zero. |
| Pre-commit analysis timeout (30s) | Terminal | Hook exits 0 (fails open). Output: `Companion: analysis timed out. Commit proceeded without security gate. Review findings in VS Code.` Audit trail entry written. |

### Security Team Dashboard

| State | Surface | Treatment |
|---|---|---|
| Initial load | Overview | shadcn `Skeleton` cards (4-6) matching metric card grid layout. Resolves on data fetch. |
| Empty escalation queue | Escalation Queue | Centered: `display-sm` "No open escalations." Body: "The team is on track." No primary action button (there's nothing to do). |
| New escalation arrived (live) | Escalation Queue | Row animates in at top of list. A subtle pulse on the severity badge for 3 seconds, then static. No audio notification. |
| CVE affects 0 teams | CVE Alerts | Row shows "No affected teams" in `foreground-muted`. Still visible — unacknowledged CVEs are not hidden. |
| Audit export in progress | Audit Trail | Button shows spinner + "Exporting…"; disabled during export. Toast on completion: "Export ready — [Download JSON]" |
| Sentinel sync disconnected | Settings / status bar | A `$(warning)` indicator in the sidebar nav next to Settings. Settings surface shows: "Sentinel connection interrupted — check workspace ID and key." No data loss; events queue locally. |
| Session timeout | All surfaces | shadcn `Dialog` (not a page redirect): "Your session has expired. Sign in again to continue." Pre-fills the user's email if recoverable from session storage. |

## Interaction Primitives

### VS Code Extension

**The developer never hunts for findings.** Findings come to the developer in the editor context; the companion's navigation model is zero-navigation.

- `Ctrl+.` / `Cmd+.` — Accept Secure Fix (when a finding diagnostic is selected). Fires immediately, no secondary prompt.
- `Escape` — Collapse Interrupt finding panel to squiggle.
- `Tab` — Move focus from code to finding panel action buttons.
- `Enter` (in finding panel) — Trigger focused action button.
- No compound keyboard shortcuts invented for the companion — VS Code keyboard shortcuts are the contract.

**Banned in the extension:**
- Auto-expanding panels on file open (even if findings exist — let the developer start their work)
- Playing sounds or showing OS-level notifications for Low/Medium findings
- Opening a new tab, panel, or editor view without explicit developer action
- Requiring the developer to navigate to the companion sidebar to see a finding (findings live in the editor)

### Security Team Dashboard

**Keyboard-first for power users; mouse-safe for all.**

- `⌘K` / `Ctrl+K` — Command palette (universal)
- `g e` — Go to Escalation Queue
- `g v` — Go to Vulnerability Trends
- `g c` — Go to CVE Alerts
- `g d` — Go to Developer Insights
- `g a` — Go to Audit Trail
- `g p` — Go to Policy
- `a` — Approve focused escalation row
- `r` — Reject focused escalation row
- `Escape` — Close expanded drawer / close command palette

**Banned on the dashboard:**
- Page refreshes to update data (use WebSocket or polling with in-place row updates)
- Infinite scroll (pagination with explicit "load more" or page controls)
- Drag-and-drop reordering of any list in v1
- Hover-only affordances on interactive elements (touch / keyboard parity required)

## Accessibility Floor

Behavioral. Visual contrast lives in `DESIGN.md` (dark theme tokens verified against WCAG AA; severity colors at `{colors.severity-whisper}` / `{colors.severity-interrupt}` / `{colors.severity-block}` all pass 3:1+ contrast against their respective backgrounds).

**VS Code extension:**
- Severity is communicated through color AND shape (gutter icon shape varies by tier: `●` Whisper, `▲` Interrupt, `■` Block) AND text label. Color is never the sole signal.
- Finding panels announce via `aria-live="polite"` when they expand (Interrupt) or `aria-live="assertive"` when they appear (Block — the developer must know about this).
- Override dialog is keyboard-fully-operable: reason chips are focusable and selectable with `Space`; `Tab` moves through all interactive elements; `Enter` submits; `Escape` cancels.
- Pre-commit output in the terminal is readable by screen reader users (plain text, no color dependency).

**Security team dashboard:**
- WCAG 2.2 AA across all dashboard surfaces.
- Page surface announces on navigation: "Escalation Queue, {N} open items" / "Vulnerability Trends, 30-day view."
- All table rows are keyboard navigable; `Enter` expands the inline drawer.
- Severity badges are not the only signal for finding type — the finding title always accompanies a badge.
- `Tab` order matches reading order. Modal dialogs trap focus correctly.
- Severity badges include `aria-label` with the full text: `aria-label="Critical severity"`.
- Command palette announces results count on each update via `aria-live`.

## Responsive & Platform

### VS Code Extension

The extension lives inside VS Code. Responsiveness is governed by VS Code's own panel system:

- **Editor panel (squiggles, inline panels):** Adapts to the editor's column width. Finding panels use `max-width: 520px` in the webview; at narrower column widths, they truncate gracefully (explanation text wraps; diff blocks scroll horizontally).
- **Companion sidebar:** 240px min-width; follows VS Code's sidebar resizing. At sidebar widths < 200px, the sidebar shows a collapsed summary (icon + count only).
- **Override dialog:** Fixed 400px width centered in the sidebar panel, regardless of sidebar width. Scrolls internally if content overflows.

The extension is not designed for mobile or tablet.

### Security Team Dashboard

| Breakpoint | Behavior |
|---|---|
| `≥ xl` (1280px+) | Full sidebar + 4-column metric grid + full table columns visible |
| `lg` (1024–1279px) | Full sidebar + 3-column metric grid + table condenses (hide "Last seen" column) |
| `md` (768–1023px) | Sidebar collapses to icons + 2-column metric grid + table shows name + severity + status only |
| `< md` (sm) | Sidebar becomes Sheet (hamburger trigger) + metric grid stacks to 1 column + table becomes card list |

The dashboard primary audience is desktop/laptop. Mobile is a read-only view for on-call security engineers; no approval or escalation actions on `sm` — escalation actions are desktop-only in v1. [ASSUMPTION: Security team members do not approve/reject escalations from mobile.]

## Inspiration & Anti-patterns

**Lifted from GitHub:**
- PR review comment format: clear, scannable, developer-familiar code block + explanation structure
- Check Run status display: simple pass/fail with descriptive message, no red-everywhere alarmism
- Reviewer bot identity: the companion bot has its own identity in PR comments, not the developer's name

**Lifted from Linear:**
- `g {key}` keyboard navigation on the dashboard
- Inline drawer expansion instead of navigating to a detail page
- Data density that doesn't feel cluttered — whitespace + clear hierarchy
- Status vocabulary: open / in progress / resolved (no "pending review #2 of 7 approval states")

**Lifted from Datadog:**
- Metric cards with trend indicators rather than complex charts for the overview
- Time-series charts on the detail surface (Trends), not on the overview
- Alert/finding rows with left-border color-coding for at-a-glance severity

**Rejected — SIEM fatigue model:**
The companion does not model itself on Splunk, Microsoft Sentinel's native UI, or legacy security dashboards. Those surfaces are designed for security operations, not developer-adjacent security. They use red for everything, create anxiety as the default state, and require training to read. The companion dashboard is designed to be readable by a developer manager or a team lead — not just a trained security analyst.

**Rejected — Gamification:**
No streaks, no badge achievements for "clean week," no "security score" leaderboard. The companion's success is measured in vulnerability reduction, not developer competition. Leaderboard mechanics undermine the "coaching not surveillance" principle.

**Rejected — Aggressive notification model:**
No push notifications for Low/Medium findings. No email digest per-finding. No Slack DM per-finding. Aggregate digest (daily/weekly summary) is acceptable for security teams; per-finding notifications are developer harassment.

**Rejected — Confirmation dialogs for the secure action:**
Accepting a Secure Fix requires zero confirmation. The fix is applied instantly and is undo-able. A "Are you sure you want to apply this fix?" dialog would be antithetical to the "secure action is the easiest action" principle.

## Key Flows

### Flow 1 — Priya writes a query; the companion corrects her silently (UJ-1)

Priya, a backend developer at a fintech startup, is building a user search endpoint. She's authenticated in VS Code, working on `src/api/users.ts`.

1. She types: `` const results = await db.query(`SELECT * FROM users WHERE email = '${req.query.email}'`) ``
2. 800ms after she stops typing: a yellow squiggle appears under `${req.query.email}`. A gutter dot appears (`●`, yellow). Inline text at the end of the line: `· SQL injection risk`.
3. She doesn't stop. She finishes the function and moves to the next line.
4. She saves the file (`Ctrl+S`). The Interrupt panel expands below line 12: **SQL Injection — High Risk** with orange left border. "The `email` parameter flows directly into this query without sanitization. An attacker who controls this value can exfiltrate your entire users table."
5. She presses `Ctrl+.`. The fix is applied instantly: `` db.query('SELECT * FROM users WHERE email = ?', [req.query.email]) ``. The panel closes. **`✓ Secure fix applied`** toast appears for 2.5 seconds.
6. **Climax:** The squiggle is gone. The status bar reads `$(shield) Secure`. Priya never left her file. Total time: ~5 seconds.

Failure: companion backend is unreachable → analysis runs rule-only → finding appears as "Unverified" → fix is offered but labeled "Review before accepting — unverified finding." Priya sees the same flow with a `?` badge instead of the orange severity badge.

---

### Flow 2 — Marcus dismisses a Medium finding with a reason (UJ-2)

Marcus, a senior developer, implements a file-reading utility. The companion flags a path traversal risk (Medium / Whisper tier).

1. A yellow squiggle appears under `fs.readFile(configPath)`. Inline text: `· Path traversal risk`.
2. Marcus hovers the squiggle. The hover tooltip expands: "If `configPath` is user-controlled, an attacker could read files outside the intended directory. View fix ↗".
3. He recognizes that `configPath` comes from a validated internal config object — not user input. He clicks "Dismiss" in the hover tooltip.
4. A reason chip sheet slides down within the hover tooltip: four chips. He clicks "Not user-controlled input."
5. **Climax:** The squiggle disappears immediately. A quiet audit entry is written. The security team never sees this — it's Medium tier, dismissed with a valid reason. Marcus continues without a modal, without a page transition, without a confirmation dialog.

---

### Flow 3 — Sophia tries to dismiss a Critical; the companion escalates (UJ-3)

Sophia is under deadline. The companion detects a hardcoded AWS access key in `src/config/secrets.ts`.

1. A red squiggle appears under `const AWS_KEY = 'AKIA4EXAMPLE...'`. The Block panel opens immediately (Critical — auto-expands). **"Hardcoded credential — Critical"** with red left border.
2. She reads the explanation. She clicks "Dismiss."
3. The Override dialog opens. Red severity badge at the top. "This finding is critical. A reason is required." Reason chip options. Privacy note: *"Your reason is stored locally. It's shared with the security team only if this case is escalated."*
4. Sophia selects "Other" and types: "temp for testing." She clicks "Submit Reason."
5. The AI evaluates: "temp for testing" is insufficient justification for a hardcoded production credential pattern. The dialog shows: *"This reason doesn't meet the threshold for self-dismissal of a Critical finding. The case has been escalated to your security team. You can continue working on other files while this is reviewed."*
6. **Climax:** The dialog closes. The squiggle changes to a `$(clock)` pending icon — orange, not red. The pre-commit block is lifted for *this* finding (escalation in progress). Sophia can continue working. The security team receives a Sentinel alert within 5 minutes. The audit trail captures: finding, override reason, AI evaluation outcome, escalation timestamp.

Failure: escalation notification fails to reach Sentinel → event queued locally → Sentinel receives batch when connectivity restores (within 15 minutes per NFR). Sophia's experience is unchanged.

---

### Flow 4 — David reviews the morning escalation queue (UJ-4)

David, the security lead, opens the companion dashboard at `app.companion.io`.

1. He lands on the Overview. One metric card reads: **"Open Escalations: 3"** with `↑ 2 from yesterday` in orange. He clicks the card.
2. Escalation Queue surface. Three rows, each with a Red left border ("open"). Top row: developer `dev-a3f1`, `secrets.ts`, "Hardcoded credential — Critical", reason: "temp for testing", submitted 47 minutes ago.
3. He clicks the row. Inline drawer expands: full finding text, the code segment (3 lines with the key redacted to `AKIA4EX****`), override reason, AI evaluation note ("Insufficient — hardcoded credential pattern does not match test fixture").
4. He clicks **"Reject — must remediate"**. A text area appears: *"Note to developer (optional):"* He types: "Rotate this key immediately and use environment variables. See our secrets management guide."
5. **Climax:** The row slides to "resolved" state (neutral left border, greyed out). The developer (Sophia) receives a VS Code notification: *"Your override for Hardcoded credential in secrets.ts was rejected. Remediation required. David's note: Rotate this key immediately…"* The squiggle in her editor returns as Block tier. Audit trail entry written. RLHF signal captured: "Critical hardcoded credential + reason 'temp for testing' → Security Team: Reject."

---

### Flow 5 — Elena reviews the monthly security posture report (UJ-5)

Elena, an engineering manager, opens the companion dashboard on the first Monday of the month.

1. Overview surface. Metric cards: "Critical findings this month: 4 (↓ 8 from last month)", "Mean time to remediate Critical: 2.3h", "High/Critical fix acceptance rate: 71%", "Open escalations: 1".
2. She navigates to Vulnerability Trends (`g v`). 30-day chart. SQL injection line is trending down. Hardcoded credentials spike on day 12 (an onboarding day, she recalls).
3. She navigates to Developer Insights (`g d`). Anonymized cohort view: one cohort has a notably higher dismiss rate on High findings. Suggested training topic: "Path traversal and file system security."
4. **Climax:** She exports the Trends chart as a PDF and the audit summary as CSV. Total time: 4 minutes. She emails the PDF to the CTO as part of the quarterly security review. The companion's audit trail provided the evidence; she didn't have to compile it manually.

Failure: PDF export fails → toast: "Export failed. Try again or contact support." Retry button. Data is available; the export is a rendering step, not a data issue.
