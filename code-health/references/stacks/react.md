# React / Frontend Stack Pack

Load this pack only when Phase 2 detects a React SPA. Apply alongside the universal checklists in `references/analysis-checklists.md`.

## Performance

- [ ] **Heavy library statically imported when only used on one page**: check for 3D, charting, PDF, QR, canvas, or animation libraries imported statically when used on only one route or behind a user action. Lazy-load them via `React.lazy()` or dynamic `import()`.
- [ ] **Barrel imports from UI/icon libraries**: search for top-level barrel imports (e.g., `from "@mui/material"` or icon packs) when the bundler does not tree-shake them cleanly; prefer subpath imports and check ESLint `no-restricted-imports`.
- [ ] **`key={index}` in list renders**: search for `key={index}` in `.map()` calls on reorderable/filterable lists. Array index keys cause stale DOM/component state on reorder, insert, or delete; use stable unique IDs.
- [ ] **`useEffect` missing dependency array or suppressed `exhaustive-deps`**: search for `eslint-disable.*exhaustive-deps`. Each suppression risks a stale closure or missed re-run; verify intentional omissions have a rationale comment.
- [ ] **No `AbortController` in async `useEffect`**: search for `useEffect` with `async` or `.then()` inside. Without cancellation, in-flight requests can cause race conditions where stale responses overwrite fresh data.
- [ ] **Unwired chunk-splitting config**: check whether custom chunking helpers exist without being wired into `vite.config.*` / bundler config.
- [ ] **Oversized components**: check for components exceeding the project's line limit (often >500 lines), which widen re-render surface and accumulate inline prop allocations.
- [ ] **JS animation library used for simple CSS transitions**: check if a heavy animation package is imported across many files for simple fade/slide effects CSS transitions can handle.
- [ ] **Non-critical libraries imported in the entry file**: check `main.*` / bootstrap files for page-scoped libraries that inflate the initial bundle.
- [ ] **`useState` for server data instead of SWR/React Query**: check if components fetch API data via manual `useState` + `useEffect` without caching, deduplication, or cancellation.
- [ ] **Missing `React.memo` on proven-hot list items**: check large list item components inside `.map()` where parent state updates frequently.
- [ ] **Inline function/object/array literals in props to memoized children**: search for `onClick={() => ...}`, `style={{...}}`, or `options={[...]}` passed into `React.memo` / `PureComponent` children (breaks memoization).
- [ ] **Missing route-level code splitting**: check whether route components use `React.lazy()` + `Suspense` (or framework dynamic routes).
- [ ] **Offscreen `<img>` tags missing `loading="lazy"` (and eager LCP)**: search for `<img` tags. Use `loading="lazy"` on **below-the-fold/offscreen** images only; keep **above-the-fold / LCP** images eager (with `fetchpriority="high"` or preload).
- [ ] **Large static data arrays defined inside component body**: extract invariant option/config arrays outside the component (or `useMemo` when derived).
- [ ] **Missing `useCallback` on callbacks passed to memoized children**: stabilize callbacks passed to `React.memo` children.

## Bugs

- [ ] **`window.location` used for in-app route checks instead of router hooks**: search for `window.location.pathname` or `window.location.href` used for reactive route detection in SPAs (e.g., use `useLocation()` in react-router).
- [ ] **Loose equality (`==`) instead of strict (`===`)**: search for `==` in comparisons, especially route paths and IDs.
- [ ] **`JSON.parse(localStorage.getItem(...))` without try/catch**: corrupted or tampered storage throws an uncaught `SyntaxError`; wrap in try/catch with a fallback.
- [ ] **`parseInt()` without radix parameter**: pass explicit radix (e.g., `, 10`).
- [ ] **`useEffect` cleanup resets state that should persist**: verify cleanups cancel subscriptions/requests rather than wiping unrelated persistent state.
- [ ] **`useEffect` with missing middle-case branches**: check `if/if` chains that leave stale values when a dependency transitions between cases.
- [ ] **`dangerouslySetInnerHTML` or `innerHTML` with external/API data**: even read-only parsing via `innerHTML` can execute payloads (e.g., `<img onerror>`). Use `textContent`/`document.createTextNode()` or a sanitizer.
- [ ] **`window.location.assign()` / `replace()` for SPA navigation**: causes full reloads that drop client state; use the router's navigate hook.
- [ ] **`target="_blank"` links without `rel="noopener noreferrer"` (and `window.open` without `noopener,noreferrer`)**: reverse tabnabbing risk.
- [ ] **`useState` for derived data**: compute values from props/state instead of mirroring them in state.
- [ ] **Missing `useEffect` cleanup for subscriptions**: verify `addEventListener`, timers, observables, and WebSockets clean up on unmount.
- [ ] **`encodeURIComponent` mismatch with `window.location.pathname`**: browser-decoded pathnames can diverge from encoded strings; use the router's decoded pathname.
- [ ] **Hardcoded route strings instead of route constants/matchers**: use shared route constants or router matcher helpers.

## Security

- [ ] **JWT tokens persisted in `localStorage`**: check `redux-persist` or custom storage sync reading auth tokens from `localStorage` (including cross-tab `storage` event listeners); any XSS exposes long-lived refresh tokens. Prefer httpOnly cookies for refresh tokens and in-memory access tokens.
- [ ] **WebSocket auth token in message payload or URL query string**: avoid sending tokens in WS payloads or `?token=` query params (logged by proxies/CDNs/analytics). Prefer httpOnly session cookies on `wss://` or `Sec-WebSocket-Protocol` headers where supported.
- [ ] **Third-party API keys in client-side code**: confirm unavoidable browser keys (e.g., map SDKs) are HTTP-referrer restricted and sensitive operations run behind a backend proxy.
- [ ] **Sensitive data in URL parameters**: search for `?token=`, `?key=`, `?secret=`, `?api_key=` in client code (record parameter names and file:line, replacing any literal value with `<REDACTED>`).
- [ ] **`console.error` exposing internal details in production**: check whether the production build drops/strips verbose console output or avoids logging stack traces/tokens.
- [ ] **`eval()` or `new Function()` with user input**: search for `eval(`, `new Function(`, `setTimeout(string)`, `setInterval(string)`.
- [ ] **`postMessage` without origin validation**: check `window.addEventListener("message", ...)` handlers verify `event.origin`.
- [ ] **Client-exposed env vars containing secrets**: verify public-prefixed env vars (e.g., `VITE_*`, `NEXT_PUBLIC_*`) contain no secrets (key names only; redact any value).
- [ ] **Missing CSP headers**: check whether the serving layer emits `Content-Security-Policy`.
- [ ] **`<a href={userInput}>` without validation**: reject `javascript:` URLs by validating/sanitizing dynamic `href` values.
