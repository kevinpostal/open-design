---
name: IRC FIBER — PROJECT Design System
description: Design-system package for IRC Fiber, a self-hosted open-source IRC bouncer + web client with IRCCloud-compatible dark UI, monospace message typography, and compact chat density. Source-grounded from real code and CSS parity analysis.
user-invocable: true
---

# IRC FIBER — PROJECT Design System

A reusable Claude Design skill package containing the source-backed visual system for IRC Fiber — a self-hosted IRC bouncer and web client intended as a full IRCCloud replacement.

---

## What is inside

| Artifact | Path | Purpose |
|---|---|---|
| **Canonical rules** | `DESIGN.md` | Product context, color tokens, typography, spacing, layout, components, motion, voice, and anti-patterns. |
| **CSS token sheet** | `colors_and_type.css` | 90+ CSS custom properties: backgrounds, text, accent, mIRC palette, mode prefix colors, fonts, spacing scale, radii, shadows, transitions, z-index. Includes `.midnight-theme` override class. |
| **Review previews** | `preview/*.html` | Nine focused cards: primary palette, midnight theme, typography specimens, spacing tokens, radius, shadows, buttons, inputs, message row. |
| **Brand evidence** | `preview/brand-assets.html` | Preserved source screenshots from the intake: final app state, IRCCloud reference, sidebar, message rows, member list. Loads from `assets/screenshots/` and `build/`. |
| **Build originals** | `build/` | Byte-for-byte copies of representative source snapshots from `context_local-code_IRC_FIBER_*` — preserved as evidence of the parity-analysis process. |
| **UI kit** | `ui_kits/app/` | Runnable React composition of the three-pane chat interface: Sidebar, BufferList, ChatArea, MessageRow, InputBar. Loads `colors_and_type.css` and all component JSX files. |
| **Source examples** | `source_examples/` | Substantive original code snapshots: `backend-controller.js` (IRCCloud stream-manager, 400+ lines), `capture-comparison.js` (Playwright CSS parity script, 200+ lines), `stream-handler.js` (abstract stream base class), `AGENTS.md` (testing patterns for Svelte 5 + Vitest + Playwright). |
| **Intake evidence** | `context/` | Full source-context markdown, 100+ code/image snapshots from the IRC Fiber codebase and IRCCloud CSS analysis (`local_css_rules.json`, `cloud_spacing.json`, `irccloud_chat_css_extracted.md`, parity reports, Docker Compose files, Makefile, etc.). |

## Source context

IRC Fiber is a real, deployable product. The design system was extracted from:

- **`context/source-context.md`** — product architecture, UI surfaces, capabilities, and visual system overview.
- **`context_local-code_IRC_FIBER_*`** — 100+ files: screenshots of the running app (`local_final.png`, `after-fixes.png`, `sidebar-sticky.png`, etc.), IRCCloud CSS captures (`cloud_css_rules.json`, `cloud_spacing.json`, `irccloud_chat_css_extracted.md`), Playwright comparison scripts (`capture_comparison.js`, `capture_css.js`), and parity-gap analysis (`PARITY_GAP.md`, `IMPLEMENTATION_SUMMARY.txt`, `AGENTS.md`).

Key source-backed constraints that distinguish this system from generic dark UIs:

- **Dark-first canvas at `#0e0e0e`** — measured from the running app's CSS, not guessed.
- **Monospace message typography** — Hack / SF Mono / Menlo stack, 14 px / 16 px line-height, verified against IRCCloud computed styles.
- **68 px left gutter, 118 px right gutter** — extracted from IRCCloud's live message-row padding via Playwright.
- **Mode prefix colors** — OWNER `rgb(255, 99, 71)`, ADMIN `rgb(181, 145, 0)`, OP `rgb(50, 205, 50)`, HALFOP `rgb(181, 89, 0)`, VOICED `rgb(0, 191, 255)` — verified against `irccloud_nicks_colors.json`.
- **mIRC dusk palette colors 0–15** — mapped from `irccloud_chat_css_extracted.md`.
- **One accent only at `#1e72ff`** — the product UI uses a single electric-blue accent for links, active buffers, and primary buttons. Additional color variety comes from mode prefixes and mIRC formatting.

## When to use this skill

Use this skill when:

1. **Generating or refining IRC Fiber UI** — any artifact targeting the IRC Fiber product should lock the palette, type, and spacing rules from `DESIGN.md`.
2. **Building an IRCCloud-compatible chat interface** — the message-row layout, gutters, mode-prefix colors, and mIRC palette are exact parity targets.
3. **Designing a dark developer-tool UI** — the near-black canvas, compact density, and single-accent pattern work for terminals, log viewers, dashboards, and monitoring tools.
4. **Creating a source-grounded design system** — this package demonstrates the "extract from real code, codify in tokens, then preview and componentize" workflow for any product intake.

Do NOT use this skill for: light-themed marketing pages, fintech or commerce dashboards that need multiple accent colors, or projects where warm/card-based layouts are expected.

## How to use

### Quick start (for new HTML artifacts)

1. **Read `DESIGN.md`** first — lock the visual direction, anti-patterns, and component rules before writing any code.
2. **Copy `colors_and_type.css`** into your project and import it as the first stylesheet:
   ```html
   <link rel="stylesheet" href="path/to/colors_and_type.css" />
   ```
3. **Open the matching preview card** — find the token or component you need in `preview/index.html` and inspect it in isolation.
4. **Model layout on the UI kit** — `ui_kits/app/index.html` shows how the three-pane shell, sidebar, buffer list, chat area, and composer compose together.
5. **Consult source examples** — `source_examples/backend-controller.js` shows real stream-management patterns; `source_examples/capture-comparison.js` shows the CSS parity methodology.
6. **Bind tokens to `:root` or your component's scope** — the variable names in `colors_and_type.css` match `DESIGN.md` exactly.

### For design-system integration

1. Import `colors_and_type.css` as a dependency in your build system.
2. Override specific tokens in your own `:root` block to customize (e.g., brand accent, surface colors).
3. Apply `.midnight-theme` on `<body>` for the alternative palette.
4. Use the `irf-*` utility classes (`.irf-font-mono`, `.irf-text-primary`, `.irf-bg-secondary`) for quick prototyping.

### For the UI kit

Open `ui_kits/app/index.html` in a browser (no build step). The kit runs entirely via Babel-standalone and demonstrates the full three-pane layout with live message input, sidebar expand/collapse, member list, and IRCCloud-compatible message rendering.

## Design system highlights

- **Single accent, zero bleed**: `#1e72ff` is the one and only accent — no secondary gradient, no purple, no warm tones. Mode prefixes and mIRC colors provide all other color variety.
- **Near-black canvas**: `#0e0e0e` background with `#1a1a1a`/`#242424` surface layers. No light theme default; dark is the product.
- **IRCCloud-parity layout**: 68 px left gutter, 118 px right gutter, 32×32 px letter avatar, absolute-positioned timestamp, 14 px monospace message body — all measured from the real IRCCloud chat CSS.
- **Compact density**: tight row heights (6 px first-author padding, 2 px same-author), minimal borders, whitespace as separator instead of heavy rules.
- **No AI-slop**: no warm beige backgrounds, no emoji feature icons (✨ 🚀 🎯), no rounded-left-border accent cards, no invented metrics, no gradient-on-every-surface.
- **Source-evidence backbone**: every color, spacing value, and component pattern is backed by a Playwright-computed CSS capture or direct code reading — nothing is guessed.

## Provenance

Formalized by Open Design from candidate 77ac3034-b7b8-4634-aec5-bf1a73204392.
