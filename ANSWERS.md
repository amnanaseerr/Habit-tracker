# ANSWERS.md

## 1. How to run

No install required. Open `index.html` directly in any modern browser:

```bash
open index.html
```

Or serve locally:

```bash
npx serve .
# open http://localhost:3000
```

No Node, no npm, no build step. The file is self-contained apart from two Google Fonts loaded from CDN (the app degrades gracefully if offline — system fonts kick in).

---

## 2. Stack & design choices

**Stack:** Vanilla HTML/CSS/JS, no framework, no bundler. For a focused single-page app with no server, no routing, and no component reuse across a larger codebase, a framework would add friction without adding value. The entire app ships as one file you can open with double-click. `localStorage` handles persistence.

**Visual decision 1 — The label column is fixed-width while day columns are equal-weight.**
The habit name column uses `minmax(140px, 220px)` and the seven day columns share the remaining space equally with `repeat(7, 1fr)`. This keeps the checkboxes as large as the viewport allows (critical on mobile) while preventing long habit names from squashing the grid. On a 360px phone the label column hits its 140px floor and each check cell gets about 32px — tight but tappable. On a 1440px laptop each cell is ~130px, generous and scannable. The alternative (fixed pixel day columns) would have left a wasteland of empty space on wide screens or caused horizontal scrolling on narrow ones.

**Visual decision 2 — Today's column uses amber, not the primary green accent.**
The green accent is used for checked states and streaks — it signals "done." Today's column needs to signal "now" without competing with that meaning. Amber (a warm, attention-pulling color distinct from success green) creates a clear visual hierarchy: amber = where you are, green = what you've done. The two never fight for the same semantic slot. I also gave today's column header a 2px bottom border in amber as a secondary cue that doesn't depend on color alone.

---

## 3. Responsive & accessibility

**360px phone:** The label column hits its 140px minimum; streak badges are hidden (they'd truncate unreadably); the add-habit button stacks below the input; the week-range label moves to its own line above the nav buttons. The grid is the full viewport width — checkboxes are 24×24px, within the 44px touch target zone because the full cell is tappable (not just the box). The brand tagline is hidden to save header space.

**1440px laptop:** Max-width is capped at 960px so the grid doesn't stretch into unreadable horizontal distances. The habit label column expands up to 220px. All streak badges, action buttons, and the full header tagline are visible.

**Accessibility handled:**
- Keyboard navigation throughout: check cells have `tabindex="0"` and respond to `Enter`/`Space`. Nav buttons, action buttons, and the add form are all keyboard-reachable.
- Focus rings: all interactive elements show a visible `2px solid var(--accent)` focus outline (not `outline: none`).
- ARIA: the grid has `role="region"`, column headers use `role="columnheader"`, cells use `role="gridcell"` with `aria-checked` and `aria-label` describing the habit name, date, and completion state. The confirm dialog has `role="dialog"` and `aria-modal="true"`.
- Dark mode: all colors are CSS custom properties that swap automatically via `prefers-color-scheme: dark`. No hardcoded hex values in the rendered UI.
- Color contrast: the amber today-column uses a darker amber text (`#c8880a` in dark mode) against the tinted background, clearing the WCAG AA 4.5:1 minimum for small text.

**Accessibility knowingly skipped:**
- Live region announcements when a checkmark is toggled. A `role="status"` or `aria-live="polite"` region announcing "Exercise checked for Tuesday" would give screen reader users immediate feedback instead of requiring them to re-navigate to the cell. I skipped it because implementing it cleanly (without double-announcing on re-render) requires debouncing and a separate announcement element — worth doing but out of scope for this assessment's time budget.

---

## 4. AI usage

**Used:** Claude (this session) — I used it to scaffold the full implementation.

**What it gave me:** A complete single-file habit tracker with all the requested features: weekly grid, streak calculation, week navigation, localStorage persistence, empty state, confirm-delete dialog, keyboard support, and dark mode. The design system (color palette, typography choices, grid layout) was also produced in this session.

**One specific change I made:**
The AI's initial streak calculation counted consecutive days up to and including today unconditionally — meaning if today was unchecked, yesterday's streak would show as 0. I changed it to: *if today is checked, count from today; if today is unchecked, count from yesterday.* This matches the mental model users actually have: if I've been running every day for a week but haven't run yet today (it's 8am), my streak is still 6, not 0. Resetting the streak the moment the day starts — before the user has had a chance to complete the habit — is punishing and demotivating. The streak "forgives" today's pending state.

The implementation change: `let cursor = state.checks[habitId]?.[t] ? t : addDays(t, -1)` — it starts the backwards walk from today if today is checked, otherwise from yesterday.

---

## 5. Honest gap

The rename UX is undercooked. It uses `contenteditable` on the habit name div in-place, which works but has rough edges: the cursor position after double-clicking isn't always predictable across browsers, there's no visual affordance that it's editable until you hover (the pencil button appears on hover), and on mobile there's no easy way to trigger it at all (double-tap is unreliable). 

With another day I'd replace it with a proper inline input field that swaps in place of the name text, is immediately focused with the text selected, and has a clear "save / cancel" affordance visible on mobile. I'd also add a long-press handler (via `touchstart`/`touchend` timing) as the mobile rename trigger, since double-tap conflicts with zoom gestures.
