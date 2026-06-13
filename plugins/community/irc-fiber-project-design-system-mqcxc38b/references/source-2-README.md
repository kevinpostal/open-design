# IRC FIBER — PROJECT Design System

> Self-hosted open-source IRC bouncer + web client design system.  
> Source: `context/source-context.md` and `context_local-code_IRC_FIBER_*` intake evidence.

---

## Product overview

IRC Fiber is a self-hosted, open-source IRC bouncer and web client built as a full IRCCloud replacement. It keeps users connected to multiple IRC networks, buffers the last 500 messages per channel, and resumes the message stream across devices via WebSocket `?since=<maxEid>`.

### Primary UI surfaces

- **Three-pane chat SPA**: network/buffer sidebar, main chat area, and optional channel member list.
- **Buffer header**: active buffer title, topic, and connection status.
- **Message list**: IRCCloud-compatible rows, date dividers, seen markers, and infinite scroll-up.
- **Composer**: input area with emoji picker, snippet panel, and chatter bar.
- **Settings**: 33 user preferences across 5 sub-pages.
- **Overlays**: whois, banlist, network form, join modal, uploads, pastebin.
- **Mobile**: drawer navigation, collapsible sidebars, bottom sheets.

### Core capabilities

- Multi-network IRC with auto-reconnect and exponential backoff.
- IRCv3 support: SASL (PLAIN/EXTERNAL/SCRAM-SHA-256), server-time, message-tags, account-notify, away-notify, extended-join, multi-prefix, chghost, echo-message.
- 500-message backlog per buffer, batched 200 ms appends.
- mIRC formatting (bold, italic, colors 0–98, hex RGB, strikethrough, monospace).
- URL/channel/email autolinking with embed detection.
- Message grouping for MOTD, join/part/quit, and disconnect/reconnect.
- File uploads, pastebin storage, snippets.
- Session-based auth with PBKDF2 password hashing.
- Keyboard shortcuts, slash commands, tab completion, ARIA landmarks.

### Source repository / folder references

- Frontend: Svelte 5 SPA (`frontend/src/`), TypeScript, Vite 6, Vitest 4, Playwright 1.60.
- Backend: D language (LDC2) with vibe-d; Gateway (HTTP/WS on `:8090`) + decentralized Engine workers.
- Infrastructure: Docker Compose (Redis 7, MongoDB 7, ngIRCd test server).
- Intake evidence: `context/source-context.md`, `context_local-code_IRC_FIBER_*` screenshots, `local_css_rules.json`, `cloud_spacing.json`, `irccloud_chat_css_extracted.md`.

---

## Package contents

```
.
├── DESIGN.md                    # Canonical design system rules
├── README.md                    # This file
├── SKILL.md                     # Agent-usable skill entry
├── colors_and_type.css          # Reusable CSS custom properties
├── assets/
│   └── screenshots/             # Preserved source screenshots
├── build/                       # Byte-for-byte copies of representative source snapshots
├── source_examples/             # Substantive code from intake evidence
├── preview/
│   ├── index.html               # Preview launcher
│   ├── colors-primary.html
│   ├── colors-theme-midnight.html
│   ├── typography-specimens.html
│   ├── spacing-tokens.html
│   ├── spacing-radius.html
│   ├── spacing-shadows.html
│   ├── components-buttons.html
│   ├── components-inputs.html
│   ├── components-message-row.html
│   └── brand-assets.html
└── ui_kits/
    └── app/
        ├── index.html           # Runnable React app kit
        ├── README.md
        └── components/
            ├── App.jsx
            ├── Sidebar.jsx
            ├── BufferList.jsx
            ├── ChatArea.jsx
            ├── MessageRow.jsx
            └── InputBar.jsx
```

---

## Preview manifest

| Preview card | Path | What to inspect |
|---|---|---|
| Preview index | `preview/index.html` | Launcher linking every card and the UI kit. |
| Primary palette | `preview/colors-primary.html` | Dark-theme backgrounds, text, accent, and semantic colors. |
| Midnight theme | `preview/colors-theme-midnight.html` | Alternative dark palette via `.midnight-theme`. |
| Typography | `preview/typography-specimens.html` | Sans + mono stacks, type scale, weights, message-row specimen. |
| Spacing | `preview/spacing-tokens.html` | xs–xl scale and layout constants. |
| Radius | `preview/spacing-radius.html` | `--radius-sm` through `--radius-full`. |
| Shadows | `preview/spacing-shadows.html` | `--shadow-sm` through `--shadow-xl`. |
| Buttons | `preview/components-buttons.html` | Primary, secondary, ghost, and destructive buttons. |
| Inputs | `preview/components-inputs.html` | Text inputs, error state, and composer pattern. |
| Message row | `preview/components-message-row.html` | IRCCloud-compatible row with avatar, mode prefix, author, BOT badge, timestamp, /me, join/part. |
| Brand assets | `preview/brand-assets.html` | Preserved source screenshots from `assets/screenshots/` plus byte-for-byte build copies from `build/` with evidence documentation. |
| App UI kit | `ui_kits/app/index.html` | Runnable React composition of sidebar, chat area, member list, and composer. |

---

## Reuse workflow

1. **Read `DESIGN.md`** for product context, visual foundations, components, motion, voice, and anti-patterns.
2. **Copy `colors_and_type.css`** into the target project and import it first.
3. **Open the relevant preview cards** to review tokens and component patterns before building.
4. **Browse `build/`** for byte-for-byte copies of representative source snapshots and CSS analysis files that authenticate the parity methodology behind the token values.
5. **Use the UI kit** as a reference composition for the three-pane chat layout and message rendering.
6. **Consult `source_examples/`** for original implementation patterns from the intake evidence.

---

## Design system highlights

- **Dark-first canvas**: `#0e0e0e` background, `#d6d6d6` text, single `#1e72ff` accent.
- **Monospace message typography**: Hack / SF Mono / Menlo stack for chat content and timestamps.
- **IRCCloud-compatible layout**: 68 px left gutter, 118 px right gutter, 14 px base message size.
- **Mode prefix colors**: OWNER red, ADMIN gold, OP green, HALFOP burnt orange, VOICED sky blue.
- **mIRC dusk palette**: exact colors 0–15 from IRCCloud.
- **Compact density**: tight row heights, minimal borders, whitespace-driven hierarchy.
- **No generic AI slop**: no warm beige backgrounds, no emoji feature icons, no invented stats.

---

## Notes on assets

IRC Fiber does not ship a standalone logo or wordmark file. The product identity is carried by the app UI itself. This package preserves representative source screenshots under `assets/screenshots/` rather than generating synthetic brand marks.
