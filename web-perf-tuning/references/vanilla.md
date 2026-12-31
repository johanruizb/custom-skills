# Vanilla / DOM / CSS playbook

This is also the **DOM/CSS layer for every stack**: the framework playbooks send their scroll-jank, animation, and layout cases here.

## Static sweep

| Look for | Means |
|---|---|
| Scroll/resize/input handlers doing layout reads (`getBoundingClientRect`, `offsetHeight`, `getComputedStyle`) or heavy work, unthrottled | Layout/sync work per event — rAF-gate; `{ passive: true }` for scroll/touch; debounce resize |
| Loops alternating layout reads with style writes (read → write → read → write) | **Layout thrashing** — forced synchronous layout each iteration; batch all reads, then all writes |
| Animations/transitions on `top`, `left`, `width`, `height`, `margin` | Layout every frame — animate `transform`/`opacity` (compositor-only) |
| `<img>` without `width`/`height`, `srcset`, or offscreen `loading="lazy"` | CLS plus wasted bandwidth; keep the LCP image eager (`fetchpriority="high"` / preload) and lazy-load only offscreen images |
| Render-blocking `<script>` in `<head>` without `defer`; CSS `@import` chains | Waterfall — `defer`; flatten the imports or inline critical CSS |
| Very large DOM (deep tables, thousands of rows); a listener per row | Style/layout cost per change — virtualize or paginate, `content-visibility: auto`, event delegation |
| Big synchronous loops or `JSON.parse` of large payloads on the main thread | Long tasks — chunk with `setTimeout` / `scheduler.yield()` where available, or move to a Web Worker |
| Fonts without preload or `font-display`; no `preconnect` to API/font origins | Blocking text and LCP |
| Synchronous XHR; sequential `await`s that could be `Promise.all` | Waterfall and blocked parsing |

## Measuring

Chrome Performance (core recipe, Phase 2) shows this directly: Rendering/Painting time, forced-reflow warnings (layout recalculated right after script), and the FPS meter during scroll. The Coverage tab (DevTools → More tools) lists unused JS/CSS per load — a quick bundle-fat number.

Apply fixes in table order above (input/scroll handlers and layout batching before animations, media/LCP, render-blocking scripts, giant DOM, and main-thread chunking).
