# agentic-web — Design rules (DESIGN.md)

> Colors, type, spacing and components are set from the tokens below. Detailed token checks use the `design-md` skill.
> Last updated: 2026-12-25

## Color

The three example sites share a warm paper palette in `examples/*/styles.css` (`:root`):

| Token | Value | Use |
|---|---|---|
| `--paper` / `--paper-deep` | `#fbf6ef` / `#f4ece1` | page background and recessed bands |
| `--surface` | `#ffffff` | cards and inputs |
| `--ink` / `--ink-soft` / `--muted` | `#2a211c` / `#4d3f33` / `#6b5949` | body, secondary and helper text |
| `--line` / `--line-strong` | `#e9ddcd` / `#d8c7b2` | dividers and borders |
| `--ok` / `--ok-ink` / `--ok-bg` | `#2e8b5a` / `#1c593a` / `#eaf5ee` | success state |
| `--warn-bg` / `--warn-line` | `#fcf3e1` / `#f1c977` | warning state |
| `--error` | `#a3261b` | error text |
| `--focus` | `#216c99` (pizza) / `#d08a2c` (guesthouse, harbor tours) | focus ring |

Brand per site: pizza `--brand #a63220` / `--brand-dark #822718` / `--brand-soft #f8e6df`; guesthouse and harbor tours `--brand #1b5e73` / `--brand-dark #134657` / `--brand-soft #e3eff1`.

The runtime assistant panel reads variables set on `#agent-app` in `skills/agentify-website/templates/assistant.css`: `--ns-bg #ffffff`, `--ns-fg #1f2328`, `--ns-primary #2563eb`, `--ns-accent #2563eb`, `--ns-border #d0d7de`, `--ns-panelbg #ffffff`, `--ns-msgbg #f6f8fa`, `--ns-muted #59636e`. Set `--ns-primary` and `--ns-accent` to the site palette; white text sits on both.

## Font

- Display `Fredoka` (300–700) and text `Nunito` (200–1000) are self-hosted from `examples/<site>/fonts/*.woff2` under the SIL Open Font License, with `system-ui, sans-serif` fallback. No page loads a font from another server.
- Codes, addresses and monospace: `--mono: ui-monospace, "SF Mono", Menlo, Consolas, monospace`.
- The runtime panel uses `--ns-font: system-ui, sans-serif`; control text is 13–16px, headings 1.25em / 700.

## Spacing

- Base unit 4px. Common steps: 4 · 8 · 12 · 16 · 24 · 32 · 48.
- Layout: `main, footer { max-width: 1120px; padding: 24px }`; header gap 24px; the assistant section starts at `margin-top: 48px`; the assistant panel grid uses `gap: 16px`.
- Radius: 18px cards (`--radius`), 12px runtime widgets and agent list, 10px choice rows, 8px buttons and inputs.
- Elevation: `--shadow: 0 10px 30px rgba(77, 63, 51, .10)` and `--shadow-lift: 0 30px 80px rgba(42, 33, 28, .35)`.

## Components

- **Button** (`.ns-w-btn`, `.ns-consent-actions button`): padding 8px 16px, 8px radius, white on `--ns-primary`; hover swaps the border to the primary color; `:focus-visible` draws a 3px solid `--focus` ring with 3px offset.
- **Input / select / textarea**: 7px 9px padding, 1px `--ns-border`, 8px radius, 14px font; focus uses the site `--focus` ring (the chat input bar shows it on `:focus-within`).
- **Card / widget** (`.ns-widget`): 1px border, 3px top accent (`--w`, default `--ns-primary`), 12px radius, 14px padding and 8px gap; choice rows (`.ns-w-choice`) use a 10px radius and a primary border on hover.
- **Consent card** (`.ns-consent`): `#fffbeb` background; the three actions wrap on phones and keep their labels whole (`white-space: nowrap`).
- **Dialogs** live outside `#agent-app`: native `<dialog>` with `h2 { font: 700 1.25em system-ui }` and `button { margin-right: 8px }`; the review dialog is max 640px wide with a definition list.
- **Active agent node**: `box-shadow: 0 0 0 3px color-mix(in srgb, var(--ns-primary) 18%, transparent)` and a primary border.

## Accessibility

- Body text contrast must reach 4.5:1; white text sits on `--ns-primary` and `--ns-accent`, so both are darkened per site until white passes 4.5:1.
- Every focusable control shows a visible `:focus-visible` ring (3px solid `--focus`, 3px offset); inputs also change border color on `:focus`.
- Radio groups are grouped under a `<legend>`, each field links to its description for screen readers, sections use `aria-labelledby` and navigation uses `aria-label`.
- Long links and message text use `overflow-wrap: break-word` / `anywhere`; consent buttons never split their labels.
- State is always written in text next to its color (`.ns-turn-status`, error and confirmation messages); color is never the only signal.
