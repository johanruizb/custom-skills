# React / Frontend Stack Pack

Load this pack only when Phase 2 detects a React SPA. Apply alongside the universal checklists in `references/analysis-checklists.md`.

## Performance

- [ ] **Heavy library statically imported when only used on one page**: check for `three.js`, `framer-motion`, `react-helmet`, `qrcode`, `react-signature-canvas`, `jspdf`, `html-to-image`, `html5-qrcode` in static imports. Each should be lazy-loaded via `React.lazy()` or dynamic `import()` if only used on a single route or behind a user action.
- [ ] **Barrel imports from MUI**: search for `from "@mui/material"` (barrel). Each barrel import prevents tree-shaking. Should be `from "@mui/material/Button"` etc. Check project ESLint config for `no-restricted-imports` rule.
- [ ] **`key={index}` in list renders**: search for `key={index}` in `.map()` calls. Array index as key causes React to reuse DOM nodes incorrectly on reorder/insert/delete. Should use stable unique IDs from data.
- [ ] **`useEffect` missing dependency array or suppressed `exhaustive-deps`**: search for `eslint-disable.*exhaustive-deps`. Each suppression is a potential stale closure or missing re-run. Review each: mount-only effects should use a `useMount` hook; effects with intentionally omitted deps need a comment.
- [ ] **No `AbortController` in async `useEffect`**: search for `useEffect` with `async` or `.then()` inside. Without `AbortController`, in-flight requests continue after unmount, causing setState-after-unmount warnings and potential race conditions where stale responses overwrite fresh data.
- [ ] **`manualChunks` not wired into Vite/Rollup config**: check if a `manualChunks.js` helper exists but `vite.config.js` has no `build.rollupOptions.output.manualChunks`. Dead code or suboptimal chunking.
- [ ] **Large components exceeding project line limit**: check for files >500 lines (or project's stated limit). Large components have more re-render surface, harder to `React.memo`, and often contain inline object/array literals recreated every render.
- [ ] **`framer-motion` used for simple CSS transitions**: check if `framer-motion` is imported in 10+ files for simple fade/slide animations that could use CSS transitions or MUI `Fade`/`Grow`/`Slide` components instead.
- [ ] **`react-helmet` in bootstrap entry point**: check `main.jsx` or entry file for `import { Helmet } from "react-helmet"`. This forces the library into the initial bundle. Defer to a component inside the app tree.
- [ ] **`useState` for server data instead of SWR/React Query**: check if components use `useState` + `useEffect` for API data instead of a caching library. SWR/React Query provide deduplication, caching, revalidation, and cancellation.
- [ ] **Missing `React.memo` on frequently re-rendered list items**: check if list item components (inside `.map()`) are wrapped in `React.memo`. Without it, every parent re-render re-renders all list items.
- [ ] **Inline function/object/array literals in JSX props**: search for patterns like `onClick={() => ...}` or `style={{...}}` or `options={[...]}` inside render. These create new references every render, defeating `React.memo` and `PureComponent`.
- [ ] **Missing code splitting on route level**: check if route components use `React.lazy()` + `Suspense`. Without it, all page code is in the initial bundle.
- [ ] **`<img>` tags without lazy loading**: search for `<img` without `loading="lazy"`. Images above the fold should use native lazy loading.
- [ ] **Large static data arrays defined inside component body**: check for `const options = [...]` or `const config = {...}` inside the component function. These are recreated every render. Extract outside the component or use `useMemo`.
- [ ] **Missing `useCallback` on callbacks passed to child `React.memo` components**: search for callbacks defined inline in render that are passed to memoized children. Without `useCallback`, the child receives a new reference every render and `memo` is defeated.

## Bugs

- [ ] **`window.location` used for in-app route checks instead of `useLocation()`**: search for `window.location.pathname` or `window.location.href` used for route detection. In SPAs, `useLocation()` from react-router is reactive; `window.location` is not and causes stale checks after SPA navigation.
- [ ] **Loose equality (`==`) instead of strict (`===`)**: search for `==` in comparisons. Type coercion can cause unexpected matches (e.g., `"1" == 1`, `[1] == 1`). Check especially in route path comparisons and ID comparisons.
- [ ] **`JSON.parse(localStorage.getItem(...))` without try/catch**: search for `JSON.parse(localStorage`. Corrupted localStorage data throws an uncaught `SyntaxError`. Wrap in try/catch with a default value.
- [ ] **`parseInt()` without radix parameter**: search for `parseInt(` without `, 10)` or `, 2)` etc. While modern browsers default to base 10, legacy environments may interpret leading zeros as octal.
- [ ] **`useEffect` cleanup resets state that should persist**: check if cleanup functions reset auth state, form data, or other persistent state. Cleanup should cancel in-flight requests, not reset derived state.
- [ ] **`useEffect` with missing middle-case branches**: check effects with `if/if` (not `if/else if/else`) that don't cover all possible values of their dependency. Missing branches leave state unchanged from the previous value.
- [ ] **Mutable default parameters**: search for `function f(x = {})` or `function f(x = [])`. In JavaScript, default parameters are re-evaluated each call (unlike Python), but the pattern is still a code smell for confusion.
- [ ] **`dangerouslySetInnerHTML` or `innerHTML` with external data**: search for `innerHTML` and `dangerouslySetInnerHTML`. Even if the result is only read back (e.g., `div.innerHTML = text; return div.textContent`), the innerHTML assignment can trigger side effects with crafted payloads.
- [ ] **`window.location.assign()` or `window.location.replace()` for SPA navigation**: search for `window.location.assign(` and `window.location.replace(`. In SPAs, use `useNavigate()` from react-router. Full page reloads lose app state.
- [ ] **`target="_blank"` links without `rel="noopener noreferrer"`**: search for `target="_blank"` without `rel="noopener noreferrer"` on `<a>` tags. Reverse tabnabbing vulnerability.
- [ ] **`key={index}` in list renders causing stale state**: search for `key={index}` in `.map()` calls. When items are deleted from the middle, the last item's component gets the key of the deleted one, potentially showing stale state (e.g., checked checkboxes, expanded accordions).
- [ ] **Race condition: async effect without cancellation**: search for `useEffect` with `async` or `.then()` inside and no `AbortController`. If the component unmounts or deps change before the async call completes, the callback may set state on an unmounted component or overwrite newer data with stale results.
- [ ] **`useState` for derived data**: check if `useState` is used for values that can be computed from props or other state. This causes sync bugs when the source data changes but the derived state isn't updated.
- [ ] **Missing `useEffect` cleanup for subscriptions**: search for `addEventListener`, `setInterval`, `setTimeout`, `Observable.subscribe`, or WebSocket in `useEffect` without corresponding cleanup (`removeEventListener`, `clearInterval`, `clearTimeout`, `unsubscribe`, `close`).
- [ ] **`encodeURIComponent` mismatch with `window.location.pathname`**: `window.location.pathname` returns the URL-encoded path. Comparing it with a string that was `encodeURIComponent`'d may fail if the browser decodes the pathname. Use `useLocation().pathname` from react-router (decoded).
- [ ] **Hardcoded route strings instead of route constants**: search for `=== "/path"` or `=== "/path/"` in route checks. If routes change, all hardcoded checks break. Use route constants or `useMatch()`.

## Security

- [ ] **JWT tokens in localStorage via Redux Persist**: check if `redux-persist` stores the session reducer (containing `token` and `refreshToken`) in `localStorage`. Any XSS vulnerability gives the attacker full access to long-lived refresh tokens. Prefer httpOnly cookies for refresh tokens, in-memory for access tokens.
- [ ] **WebSocket sends token in message payload**: check if `ws.send(JSON.stringify({ type: "auth", token }))` is used on WebSocket open. The token is visible in message payloads (server logs, ws:// dev traffic). Prefer `Sec-WebSocket-Protocol` header or query parameter on `wss://` URL.
- [ ] **`innerHTML` or `dangerouslySetInnerHTML` with external/API data**: search for `innerHTML` and `dangerouslySetInnerHTML`. Even if the result is only read back as text, the innerHTML assignment can trigger side effects (e.g., `<img onerror>` handlers). Use `document.createTextNode()` or a textarea-based entity decoder.
- [ ] **`window.open()` without `noopener,noreferrer` for external URLs**: search for `window.open(url, "_blank")` without third argument. The opened page can access `window.opener` and redirect the parent page (reverse tabnabbing).
- [ ] **`target="_blank"` links without `rel="noopener noreferrer"`**: search for `target="_blank"` on `<a>` tags without `rel="noopener noreferrer"`. Same reverse tabnabbing risk as `window.open()`.
- [ ] **Google Maps / third-party API keys in client-side code**: check for `useJsApiLoader({ googleMapsApiKey: ... })` or similar. While unavoidable for some JS APIs, ensure keys are restricted by HTTP referrer in the provider's console. Prefer backend proxy for sensitive operations (geocoding, etc.).
- [ ] **Sensitive data in URL parameters**: search for `?token=`, `?key=`, `?secret=`, `?api_key=` in client-side code. URL parameters are logged by proxies, CDNs, and analytics services.
- [ ] **`console.error` with full error details in production**: check if Vite/Rollup config drops `console` in production builds (`drop: ["console", "debugger"]`). If not, error details (stack traces, paths, component info) are exposed in browser DevTools.
- [ ] **`eval()` or `new Function()` with user input**: search for `eval(`, `new Function(`, `setTimeout(string)`, `setInterval(string)`. These execute arbitrary code in the user's browser.
- [ ] **`postMessage` without origin validation**: search for `window.addEventListener("message", ...)` without checking `event.origin`. Unvalidated postMessage handlers can receive messages from any origin.
- [ ] **Cross-tab sync reading persisted Redux state**: check if `useCrossTabSync` or similar parses `localStorage` data from `storage` events. This confirms the full session (including tokens) is serialized in localStorage. Mitigate by moving tokens to httpOnly cookies.
- [ ] **Unsafe `JSON.parse(localStorage.getItem(...))`**: search for `JSON.parse(localStorage`. Corrupted or malicious localStorage data throws an uncaught `SyntaxError`. Always wrap in try/catch.
- [ ] **`import.meta.env` variables exposed in client bundle**: check that `.env` variables prefixed with `VITE_` (or framework equivalent) don't contain secrets. All env vars in the client bundle are visible in browser DevTools.
- [ ] **Missing CSP headers**: check if the server sets `Content-Security-Policy` headers. Without CSP, XSS vulnerabilities are easier to exploit. CSP can mitigate injection even if other defenses fail.
- [ ] **`<a href={userInput}>` without validation**: search for `<a href={...}>` where the href comes from user input or API data. `javascript:` URLs in href attributes can execute arbitrary code. Validate or sanitize href values.
