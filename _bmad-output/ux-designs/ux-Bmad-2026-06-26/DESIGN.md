---
name: AI Security Companion
status: final
created: 2026-06-26
updated: 2026-06-26
sources:
  - _bmad-output/prds/prd-Bmad-2026-06-26/prd.md
  - _bmad-output/prds/prd-Bmad-2026-06-26/addendum.md

colors:
  # ── Primary (action / trust) ──────────────────────────────────────
  primary: '#3B82F6'
  primary-foreground: '#FFFFFF'
  primary-hover: '#2563EB'
  primary-subtle: 'rgba(59,130,246,0.12)'

  # ── Severity palette ──────────────────────────────────────────────
  # Whisper / Low-Medium (Yellow — ambient, non-disruptive)
  severity-whisper: '#EAB308'
  severity-whisper-bg: 'rgba(234,179,8,0.10)'
  severity-whisper-fg: '#FEF08A'

  # Interrupt / High (Orange — visible, requires attention)
  severity-interrupt: '#F97316'
  severity-interrupt-bg: 'rgba(249,115,22,0.12)'
  severity-interrupt-fg: '#FED7AA'

  # Block / Critical (Red — urgent, gates commit)
  severity-block: '#EF4444'
  severity-block-bg: 'rgba(239,68,68,0.12)'
  severity-block-fg: '#FECACA'

  # ── Success (fix applied) ─────────────────────────────────────────
  success: '#22C55E'
  success-bg: 'rgba(34,197,94,0.12)'
  success-fg: '#BBF7D0'

  # ── Backgrounds (dark-first; VS Code extension uses --vscode-* vars)
  background: '#141414'
  background-elevated: '#1E1E1E'
  background-panel: '#1C1C1C'
  surface: '#242424'
  surface-hover: '#2C2C2C'
  surface-active: '#303030'
  overlay: 'rgba(0,0,0,0.65)'

  # ── Foregrounds ────────────────────────────────────────────────────
  foreground: '#E4E4E7'
  foreground-secondary: '#A1A1AA'
  foreground-muted: '#71717A'
  foreground-disabled: '#52525B'

  # ── Borders ────────────────────────────────────────────────────────
  border: '#2E2E2E'
  border-subtle: '#232323'
  border-strong: '#3F3F46'

  # ── VS Code extension (webview surfaces inherit VS Code's own theming)
  # These aliases map to VS Code CSS custom properties at runtime.
  # Not used in dashboard; dashboard uses the tokens above.
  vscode-bg: 'var(--vscode-editor-background)'
  vscode-fg: 'var(--vscode-editor-foreground)'
  vscode-panel-bg: 'var(--vscode-sideBar-background)'
  vscode-border: 'var(--vscode-panel-border)'
  vscode-input-bg: 'var(--vscode-input-background)'
  vscode-button-bg: 'var(--vscode-button-background)'

typography:
  # VS Code extension: font-family inherits --vscode-font-family (user's chosen editor font)
  # Dashboard: Geist Sans (clean, modern, developer-adjacent)

  display:
    fontFamily: "'Geist', 'Inter', system-ui, sans-serif"
    fontSize: 28px
    fontWeight: '600'
    lineHeight: '1.2'
    letterSpacing: '-0.02em'

  display-sm:
    fontFamily: "'Geist', 'Inter', system-ui, sans-serif"
    fontSize: 20px
    fontWeight: '600'
    lineHeight: '1.25'
    letterSpacing: '-0.01em'

  heading:
    fontFamily: "'Geist', 'Inter', system-ui, sans-serif"
    fontSize: 15px
    fontWeight: '600'
    lineHeight: '1.4'

  body:
    fontFamily: "'Geist', 'Inter', system-ui, sans-serif"
    fontSize: 13px
    fontWeight: '400'
    lineHeight: '1.6'

  body-sm:
    fontFamily: "'Geist', 'Inter', system-ui, sans-serif"
    fontSize: 12px
    fontWeight: '400'
    lineHeight: '1.5'

  label:
    fontFamily: "'Geist', 'Inter', system-ui, sans-serif"
    fontSize: 11px
    fontWeight: '500'
    lineHeight: '1.4'
    letterSpacing: '0.04em'
    textTransform: 'uppercase'

  # VS Code extension inline text uses var(--vscode-font-family) and var(--vscode-font-size)
  code:
    fontFamily: "'Geist Mono', 'JetBrains Mono', 'Fira Code', monospace"
    fontSize: 12px
    fontWeight: '400'
    lineHeight: '1.6'

rounded:
  # Sharp-but-not-square: reads as professional tool, not consumer app
  xs: 3px
  sm: 4px
  md: 6px
  lg: 8px
  xl: 12px
  pill: 9999px

spacing:
  # 4-base scale. VS Code webviews use --vscode-editor-font-size as baseline.
  1: 4px
  2: 8px
  3: 12px
  4: 16px
  5: 20px
  6: 24px
  8: 32px
  10: 40px
  12: 48px

components:
  # ── Extension: Inline diagnostic (gutter icon + squiggle) ──────────
  diagnostic-whisper:
    squiggle-color: '{colors.severity-whisper}'
    gutter-icon-color: '{colors.severity-whisper}'
    inline-hint-color: '{colors.severity-whisper-fg}'
    inline-hint-bg: '{colors.severity-whisper-bg}'

  diagnostic-interrupt:
    squiggle-color: '{colors.severity-interrupt}'
    gutter-icon-color: '{colors.severity-interrupt}'
    panel-border-left: '3px solid {colors.severity-interrupt}'

  diagnostic-block:
    squiggle-color: '{colors.severity-block}'
    gutter-icon-color: '{colors.severity-block}'
    panel-border-left: '3px solid {colors.severity-block}'

  # ── Extension: Finding panel (webview) ────────────────────────────
  finding-panel:
    background: '{colors.vscode-panel-bg}'
    border: '1px solid {colors.vscode-border}'
    border-radius: '{rounded.md}'
    padding: '{spacing.4}'

  # ── Extension: Fix confirmation toast ─────────────────────────────
  fix-toast:
    background: '{colors.success-bg}'
    border: '1px solid {colors.success}'
    foreground: '{colors.success-fg}'
    border-radius: '{rounded.sm}'

  # ── Extension: Override dialog ────────────────────────────────────
  override-dialog:
    background: '{colors.vscode-panel-bg}'
    border: '1px solid {colors.severity-block}'
    border-radius: '{rounded.md}'

  # ── Dashboard: Severity badge ──────────────────────────────────────
  badge-whisper:
    background: '{colors.severity-whisper-bg}'
    foreground: '{colors.severity-whisper-fg}'
    border: '1px solid rgba(234,179,8,0.25)'
    border-radius: '{rounded.pill}'

  badge-interrupt:
    background: '{colors.severity-interrupt-bg}'
    foreground: '{colors.severity-interrupt-fg}'
    border: '1px solid rgba(249,115,22,0.25)'
    border-radius: '{rounded.pill}'

  badge-block:
    background: '{colors.severity-block-bg}'
    foreground: '{colors.severity-block-fg}'
    border: '1px solid rgba(239,68,68,0.25)'
    border-radius: '{rounded.pill}'

  # ── Dashboard: Primary button ──────────────────────────────────────
  button-primary:
    background: '{colors.primary}'
    foreground: '{colors.primary-foreground}'
    hover-background: '{colors.primary-hover}'
    border-radius: '{rounded.md}'

  # ── Dashboard: Metric card ─────────────────────────────────────────
  metric-card:
    background: '{colors.surface}'
    border: '1px solid {colors.border}'
    border-radius: '{rounded.lg}'
    padding: '{spacing.5}'

  # ── Dashboard: Table row ───────────────────────────────────────────
  table-row:
    border-bottom: '1px solid {colors.border-subtle}'
    hover-background: '{colors.surface-hover}'

  # ── Dashboard: Alert/escalation row ───────────────────────────────
  escalation-row-open:
    border-left: '3px solid {colors.severity-block}'
    background: '{colors.severity-block-bg}'
  escalation-row-pending:
    border-left: '3px solid {colors.severity-interrupt}'
    background: '{colors.severity-interrupt-bg}'
  escalation-row-resolved:
    border-left: '3px solid {colors.border}'
    background: 'transparent'
---

## Brand & Style

The AI Security Companion wears two faces — one lives inside the developer's IDE, the other lives in the security team's browser. Both faces share the same personality: a **knowledgeable teammate**, not a security auditor. The tone is calm, direct, and supportive. The interface stays out of the way while code is flowing and steps forward only when the risk justifies it.

**Visual discipline is the primary brand vehicle.** The companion earns trust by being precise, quiet when appropriate, and never crying wolf. An interface that over-communicates trains developers to ignore it; one that under-communicates misses its purpose. The severity palette (`{colors.severity-whisper}` / `{colors.severity-interrupt}` / `{colors.severity-block}`) is the companion's emotional register — Yellow says "worth a glance," Orange says "worth your attention," Red says "stop here."

The companion is a **dark-first product**. VS Code's default is dark; developers spend their days in dark environments; the dashboard is built to live beside their editor, not contrast with it. Light mode is not a v1 concern.

References: GitHub (clarity, developer familiarity), Linear (minimal, keyboard-first, no visual noise), Datadog (data-dense but readable, time-series confidence, metric cards that don't look like a hospital monitor).

Anti-references: security tools that use red for everything (SIEM fatigue); productivity tools with gamification and badges; enterprise dashboards that require 30 minutes of onboarding.

## Colors

The palette is **four semantic tiers**:

1. **Primary Blue (`{colors.primary}`)** — the companion's brand color. Used on primary buttons, active states, focus rings, "Accept Secure Fix" CTA, and link underlines. It communicates action and trust without urgency. Never used to indicate a finding severity.

2. **Severity palette** — three colors that map directly to UX tiers. Each exists in three weights: the core color, a low-opacity background tint (12%), and a lighter foreground-readable tint:
   - **Yellow (`{colors.severity-whisper}`)** — Low/Medium findings. Ambient; non-urgent. A squiggle, a gutter dot, a barely-there hint. Yellow says "I noticed something; come back when you're ready."
   - **Orange (`{colors.severity-interrupt}`)** — High findings. Clearly visible; warrants attention. Panel border, icon, and badge are Orange. Orange says "look at this before you move on."
   - **Red (`{colors.severity-block}`)** — Critical findings. Gates the commit. Red says "this cannot ship." Used sparingly precisely because it means something severe when it appears.

3. **Success Green (`{colors.success}`)** — the "✓ Secure fix applied" confirmation. One moment of positive reinforcement. Not used for badges, states, or any purpose other than "fix was accepted and applied."

4. **Surface scale** — `{colors.background}` through `{colors.surface-active}` — the neutral dark shell that everything lives on. No gradients. No decorative color. The severity colors are the only chromatic voice.

**Forbidden uses:** using `{colors.primary}` for finding severity; using `{colors.severity-block}` decoratively; using more than one severity color on the same UI element; using `{colors.success}` outside of "fix applied" confirmation.

## Typography

Developer tools live in a world of code. Typography must be **functional before it is beautiful** — clear hierarchy, fast scanability, no decorative serifs.

- **Display / Display-sm** — section headlines in the security team dashboard (posture score, empty states, section titles). Used sparingly; not used in the VS Code extension.
- **Heading** — panel titles, card headers, column labels. The visual anchor for a block of content.
- **Body / Body-sm** — all explanation text, descriptions, justification prompts. Body is 13px; body-sm is 12px (inline code comments, metadata).
- **Label** — small-caps metadata: severity tier name ("CRITICAL"), timestamp relative ("3 min ago"), section categorization.
- **Code** — Geist Mono. Used for: code snippets in the Finding panel, before/after diff blocks, Secure Fix preview, CVE IDs and CWE IDs rendered inline with findings.

**VS Code extension surfaces** inherit `var(--vscode-font-family)` and `var(--vscode-font-size)` — the user's chosen editor font. The companion never overrides the developer's editor font preference.

## Layout & Spacing

**VS Code extension:** compact. Finding panels fit within 400px max-width in the editor sidebar. Inline hints are single-line. Override dialogs use VS Code's native input treatment. Nothing competes with the code for visual weight.

**Security team dashboard:** `max-w-7xl` (1280px) centered layout. Left sidebar navigation (240px fixed). Main content area is a 12-column grid. Metric cards use a 4-column grid on wide viewports, 2-column on medium, stacked on mobile. Sidebar navigation collapses to icons at `md` (768px); a sheet on `sm`.

Spacing follows the 4-base scale (`{spacing.1}` through `{spacing.12}`). Padding inside cards: `{spacing.5}`. Gutter between cards: `{spacing.4}`. Section separation: `{spacing.8}`.

Whitespace is generous. Each section breathes. Information density is Datadog-inspired (multiple metrics visible without scroll) but not Datadog-cluttered (each metric has a label, value, and trend — nothing more unless the user drills in).

## Elevation & Depth

Dark-mode elevation is expressed through **surface tone**, not shadow. Elements closer to the user appear on lighter surface colors:

- `{colors.background}` (#141414) — page background, behind everything
- `{colors.background-elevated}` (#1E1E1E) — cards, panels, the dashboard main area
- `{colors.surface}` (#242424) — interactive elements: table rows, select dropdowns, input fields
- `{colors.surface-hover}` (#2C2C2C) — hover state
- `{colors.surface-active}` (#303030) — selected/active state

`{colors.overlay}` (rgba 0,0,0,0.65) backs modal dialogs and the override dialog backdrop.

Shadows are used only for floating elements: the Finding panel when it appears over the editor (`box-shadow: 0 4px 16px rgba(0,0,0,0.5)`), and modal dialogs. Everything else uses surface tone.

## Shapes

`{rounded.md}` (6px) is the standard radius — professional enough to feel tool-like, soft enough to feel modern. Not pill; not sharp rectangle.

- **Inline hints / diagnostic chips:** `{rounded.sm}` (4px) — tight, code-adjacent
- **Finding panel, override dialog, metric cards:** `{rounded.md}` (6px)
- **Dashboard cards, dialogs:** `{rounded.lg}` (8px)
- **Severity badges:** `{rounded.pill}` — pills are the exception, reserved for the severity label ("CRITICAL", "HIGH", "MEDIUM", "LOW") where a contained shape signals "this is a classification"
- **Input fields:** `{rounded.sm}` (4px) — conventional for form inputs in developer tools

## Components

### VS Code Extension

**Diagnostic (inline, Whisper)**
Renders as a `{components.diagnostic-whisper.squiggle-color}` dotted underline on the affected token(s). A `{components.diagnostic-whisper.gutter-icon-color}` dot in the gutter (not a warning icon — a small circle, subtle). An inline text hint appears to the right of the line end: `· Yellow: path traversal risk` in `{components.diagnostic-whisper.inline-hint-color}` at `{typography.body-sm}`. No panel expansion, no hover required. Visible but ignorable.

**Diagnostic (panel, Interrupt)**
The finding expands into a structured inline panel below the affected code block. The panel has a `{components.diagnostic-interrupt.panel-border-left}` left border. Inside: severity badge (Orange pill), vulnerability type heading, explanation paragraph (1-3 sentences), attack scenario (1 sentence, italic), then a two-pane diff block showing the current code and Secure Fix. Three action buttons: **Accept Secure Fix** (primary blue, keyboard default), **Dismiss ↓** (ghost), **Details ↗** (ghost, opens sidebar panel).

**Diagnostic (Block)**
Same as Interrupt panel, but border is `{components.diagnostic-block.panel-border-left}` Red. The "Accept Secure Fix" button label changes to "Fix & Unblock Commit." No collapse button — the panel stays pinned until resolved.

**Fix confirmation toast**
After accepting a fix: a brief toast appears at the bottom of the Finding panel (not the VS Code status bar) with a `{components.fix-toast.background}` background and the text `✓ Secure fix applied` in `{components.fix-toast.foreground}`. Auto-dismisses after 2.5 seconds. No further action required.

**Override dialog**
A VS Code-native `showInputBox` / `QuickPick` is insufficient for this UX. Instead: a webview panel rendered as a centered modal-style overlay within the companion sidebar. Background `{components.override-dialog.background}`, `{components.override-dialog.border}` border. Contents: Red severity badge, finding description (2 lines max), a reason category selector (four chips: "Test/example code" · "Not user-controlled input" · "Risk accepted — mitigated elsewhere" · "Other"), and a conditional text area for "Other" justification. Footer: **Submit Reason** (primary blue), **Cancel** (ghost). A privacy note in `{typography.body-sm}` `{colors.foreground-muted}`: *Your reason is stored locally. It's shared with the security team only if this case is escalated.*

### Security Team Dashboard

**Metric card** — `{components.metric-card.background}` card with `{components.metric-card.border}`. Contents: a `{typography.label}` title, a `{typography.display-sm}` primary value, a `{typography.body-sm}` `{colors.foreground-secondary}` trend line ("↓ 12% from last month" in `{colors.success}` for improvement; "↑ 8% from last month" in `{colors.severity-interrupt}` for regression). No sparkline charts in v1 — number + trend text.

**Severity badge (dashboard)** — Pill-shaped, uses `{components.badge-whisper}` / `{components.badge-interrupt}` / `{components.badge-block}`. Text is always uppercase: "CRITICAL", "HIGH", "MEDIUM", "LOW".

**Escalation row** — Table row with a 3px colored left border per `{components.escalation-row-open}` (open), `{components.escalation-row-pending}` (pending review), `{components.escalation-row-resolved}` (resolved). Open rows have a subtle Red-tinted background; pending rows Orange-tinted; resolved rows neutral. Clicking any row expands an inline drawer (not a new page) showing the full finding, developer ID, override reason, and action buttons.

**Primary button** — `{components.button-primary}` spec. Label: sentence case (not ALL CAPS). Icon optional (left-aligned when present). Height: 32px in compact contexts, 36px in standalone contexts.

## Do's and Don'ts

| Do | Don't |
|---|---|
| Use `{colors.severity-block}` only for genuinely Critical findings | Use Red for warnings, cautions, or "pay attention" states |
| Use `{colors.primary}` for the default action ("Accept Secure Fix") | Use Blue to indicate any finding severity |
| Let the editor be the primary visual; the companion is secondary | Use bold colors, animations, or large panels for Low/Medium findings |
| Auto-dismiss the fix confirmation after 2.5 seconds | Leave a confirmation lingering or requiring user dismissal |
| Use the `{rounded.pill}` shape only on severity badges | Apply pill radius to buttons, cards, or inputs |
| Keep the Finding panel within the companion sidebar on Whisper hover | Auto-open a full panel for every finding on file open |
| Use `{colors.success}` exclusively for "fix applied" confirmation | Use green for any non-success meaning (e.g., "low risk") |
| Inherit `--vscode-font-family` for all extension text | Override the developer's editor font with Geist or Inter |
| Express dark-mode elevation via surface tone (`{colors.surface}` scale) | Use drop shadows on flat cards or table rows |
| Write severity labels as uppercase pills ("CRITICAL") | Spell out "This is a critical security issue" in label chips |
