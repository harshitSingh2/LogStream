# LogStream 50K (Lite): Script Wars 2026

Zero-jank virtualized log inspector built in pure vanilla HTML, CSS, and JavaScript, seeding 50,000 logs and streaming 25 logs/sec while capping `.log-row` DOM nodes at 60.

## Features
- **Hard 60-node DOM cap:** Recycles a fixed pool of at most 60 `.log-row` elements (clamped even when zoomed out), positioning rows with `transform: translateY()` inside a spacer container.
- **Batched streaming:** Ingests 25 logs/sec and flushes inside `requestAnimationFrame` with safe `textContent` and highlight spans (no `innerHTML` XSS).
- **Filtering & jump-to-match:** Level filters (`INFO`, `WARN`, `ERROR`, `DEBUG`), keyword/regex search with invalid-regex handling, and Next/Previous match jumping directly to `matchIndex * ROW_HEIGHT`.
- **Sticky auto-scroll:** Pauses immediately on upward user scroll, shows **Jump to Latest**, and includes Pause/Resume plus a live Canvas error-rate sparkline.

## Run Locally
Open `index.html` in any modern browser (zero dependencies, zero console errors).

## README Questions

### 1. Pool reuse & zoom-out DOM cap
On scroll, `renderWindow()` updates existing `.log-row` nodes from the fixed pool in place rather than rebuilding the tree, and slices the visible range to at most `POOL_LIMIT` (60) rows even if zoomed out.

### 2. Distinguishing user scroll & filtered jump math
An `isProgrammaticScroll` flag (plus `wheel`/`pointerdown`/`touchstart` detection) marks auto-scroll and jump updates so user upward scrolls immediately disengage pinning. Next/Previous Match indexes into `filteredLogs`, so `targetScrollTop = filteredIndex * ROW_HEIGHT` stays exact under any active level filter.

## Demo & Media
- Live URL: _Add deployed link_
- Screenshot / recording: _Add asset path_
