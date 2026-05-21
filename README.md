# Streak — Habit Tracker

A single-page habit tracker with weekly grids, streak counters, and full persistence.

## How to run

No build step. Open the file directly in any modern browser:

```bash
open index.html
# or just double-click index.html in your file manager
```

To serve it (optional, e.g. if you want a local URL):

```bash
npx serve .
# then open http://localhost:3000
```

**Requirements:** A modern browser (Chrome 90+, Firefox 88+, Safari 14+, Edge 90+). No Node, no npm, no bundler needed.

## Stack

Vanilla HTML + CSS + JS. No frameworks, no build tools, no dependencies. Everything ships in one `index.html` file.

- Google Fonts (DM Serif Display + DM Sans) — loaded from CDN
- `localStorage` for persistence
- CSS custom properties for theming (auto dark mode via `prefers-color-scheme`)

## Features

- Add, rename (double-click or ✎ button), and delete habits
- Weekly grid: habits × 7 days, today's column highlighted in amber
- Toggle checkmarks; future days are disabled
- Streak counter per habit (🔥 when active)
- Week navigation: prev, next, "Today" shortcut
- Full history preserved across reloads
- Empty state with quick-add example chips
- Confirm dialog before deletion
- Keyboard navigable; respects `prefers-color-scheme`
