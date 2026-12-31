# Analysis Checklists

Detailed checklists for each audit area. Use these during Phase 5 (Audit) to review each module, and during the cross-module pass (duplication, dead code, inconsistent patterns only appear when comparing modules). Every item produces a finding in the `references/finding-schema.md` format, with file:line evidence and the confidence rules from the schema section.

## Performance Checklist

### Database & Data Access
- [ ] N+1 query patterns (query inside a loop)
- [ ] Missing indexes on frequently filtered/joined columns
- [ ] Inefficient queries (SELECT *, unnecessary JOINs, missing WHERE)
- [ ] Missing pagination on large result sets
- [ ] Lack of query result caching
- [ ] Unbounded queries (no LIMIT)
- [ ] Synchronous DB calls in hot paths
- [ ] Missing connection pooling
- [ ] Transaction scope too wide (holding connections/locks unnecessarily)
- [ ] ORM misuse (lazy loading triggering unexpected queries)

### Algorithms & Data Structures
- [ ] O(n²) or worse algorithms where O(n) or O(n log n) suffices
- [ ] Linear search where hash map / set lookup would work
- [ ] Recursion without memoization on repeated subproblems
- [ ] Repeated computation of the same value (no caching/memoization)
- [ ] Inefficient string concatenation in loops (use StringBuilder/buffer)
- [ ] List where Set/Dedup structure would be more appropriate
- [ ] Sorting when only min/max needed

### Memory
- [ ] Large objects held in memory longer than needed
- [ ] Memory leaks (event listeners not removed, timers not cleared, closures capturing large scope)
- [ ] Unnecessary deep copies where references suffice
- [ ] Large arrays/buffers allocated but partially used
- [ ] Missing stream/lazy processing for large data
- [ ] Object pools missing for frequently allocated/deallocated objects

### Concurrency & Parallelism
- [ ] Blocking I/O on main/critical thread (should be async/worker)
- [ ] Missing parallelism for independent operations (sequential where parallel possible)
- [ ] Lock contention on hot paths
- [ ] Unnecessary synchronization on read-only data
- [ ] Thread/process pool misconfigured (too many/few workers)
- [ ] Missing backpressure handling for streams/queues

### Rendering & I/O
- [ ] Unnecessary re-renders (React: missing memo/useMemo, Vue: missing computed)
- [ ] Layout thrashing (read-write DOM in loop)
- [ ] Missing virtualization for large lists
- [ ] Images not optimized/resized/lazy-loaded
- [ ] Excessive HTTP requests (missing batching, missing HTTP/2)
- [ ] Missing compression (gzip/brotli) on responses
- [ ] Missing CDN for static assets
- [ ] Synchronous file I/O in request paths

### Caching
- [ ] Missing cache layer for frequently read, rarely changed data
- [ ] Cache invalidation bugs (stale data served)
- [ ] Cache too aggressive (memory waste or stale data)
- [ ] Cache key collisions
- [ ] Missing ETag/Last-Modified for conditional requests

### Configuration
- [ ] Debug mode enabled in production config
- [ ] Missing production optimizations (minification, tree-shaking, source maps in prod)
- [ ] Inefficient serializer configured (e.g., JSON where protobuf/MessagePack better)
- [ ] Connection pool sizes not tuned
- [ ] Worker/process count not tuned to CPU cores
- [ ] Missing HTTP keep-alive

### Framework/Language Specific
- [ ] Python: missing __slots__ for many instances, list vs generator, GIL-aware design
- [ ] Node.js: event loop blocking, missing stream usage, Buffer vs string
- [ ] Go: goroutine leaks, missing context cancellation, slice preallocation
- [ ] Rust: unnecessary clones, missing &str vs String, missing zero-copy
- [ ] Java: unnecessary autoboxing, missing StringBuilder, synchronized overuse
- [ ] Detect language from Phase 2 and apply language-specific checks

---

## Stack Packs (load only when detected in Phase 2)

- React SPA detected: read `references/stacks/react.md`.
- Django / DRF detected: read `references/stacks/django.md`.

## Web / UI State, Rendering & Interactive CSS (any frontend or webview)

- [ ] **Full-container DOM replacement on periodic refreshes**: check for `innerHTML = ...` or root remounts triggered by polling, clocks, or push events; prefer keyed morphing or targeted in-place updates so focus, scroll, hover, and animations survive.
- [ ] **Multi-phase flicker on background refreshes**: trace `setLoading(true) -> render -> await -> setLoading(false) -> render` chains; keep routine background polls silent so fleeting `"Updating..."` hints never shift layout or blink.
- [ ] **Pseudo-disabled controls with unguarded CSS pseudo-classes**: search for `aria-disabled="true"` or `.is-disabled` elements (such as `<span>` or `<a>` without native `:disabled`) and verify `:hover`, `:active`, and `:focus` rules exclude them (e.g., `:not(:disabled):not(.is-disabled)`). Check contrast in both light and dark themes.
- [ ] **Missing completion feedback when state stays identical**: verify manual actions (re-check, sync, refresh) surface a visible timestamp or confirmation message even when the resulting status equals the prior status.

## Contract & End-to-End Flow (cross-boundary pass)

Trace the main user-triggered async actions end-to-end (`UI -> IPC/API -> queue/debounce/worker -> event/response -> UI terminal state`):

- [ ] **Timeout budget mismatch across layers**: compare every client timeout against the sum of backend step timeouts and retries along that path; client timeout must cover the backend worst case (or stream progress/heartbeats).
- [ ] **Proxy-based completion guessing**: flag clients inferring that an async action finished from unrelated fields (e.g., polling timestamp, list length) instead of an explicit `in_progress` flag, job ID, or terminal event.
- [ ] **Command ack treated as completion**: verify enqueue/accepted responses (`mpsc.send`, queue push, `202 Accepted`) keep pending state alive until the worker publishes completion.
- [ ] **Silent rejection on debounce, cooldown, or rate limit**: check every early return before starting work; ensure the backend emits explicit status or cooldown metadata so the caller never waits silently.
- [ ] **Stale running artifact check (desktop/daemon/service)**: confirm any running or installed binary matches the audited commit/build before diagnosing reproduced symptoms.

## Bugs Checklist

### Logic Errors
- [ ] Off-by-one errors in loops/bounds
- [ ] Incorrect boolean logic (AND vs OR, De Morgan violations)
- [ ] Wrong comparison operator (= vs ==, < vs <=)
- [ ] Incorrect default values
- [ ] Mutable default arguments (Python: def f(x=[]))
- [ ] Floating point comparison without epsilon
- [ ] Integer overflow/underflow not handled
- [ ] Sign errors in arithmetic
- [ ] Null/undefined/None dereference paths
- [ ] Incorrect null/empty checks (falsy vs null vs undefined vs None)

### Edge Cases
- [ ] Empty collection / empty string / empty input not handled
- [ ] Single-element collection edge case
- [ ] Very large input (overflow, timeout, OOM)
- [ ] Unicode/encoding edge cases (BOM, combining chars, different encodings)
- [ ] Timezone and DST handling
- [ ] Leap year / date boundary handling
- [ ] Concurrent modification during iteration
- [ ] Zero / negative values where positive expected
- [ ] Maximum/minimum boundary values

### Error Handling
- [ ] Empty catch/except blocks (swallowed errors)
- [ ] Catching too broad exception (catch Exception, except:)
- [ ] Catching and re-throwing without context (losing stack trace)
- [ ] Missing error handling on I/O (file, network, DB)
- [ ] Error handling that masks the original error
- [ ] Inconsistent error handling patterns across modules
- [ ] Errors not propagated to caller
- [ ] Missing rollback/cleanup in error paths (resource leaks on failure)

### State & Consistency
- [ ] Race conditions (shared mutable state without synchronization)
- [ ] Inconsistent state after partial failure
- [ ] Global mutable state modified without synchronization
- [ ] State not validated after deserialization
- [ ] Stale references to deleted/modified objects
- [ ] Circular references causing infinite loops
- [ ] Missing state reset between operations

### API Usage
- [ ] Deprecated API usage (check against version risk profile)
- [ ] Incorrect parameter order
- [ ] Missing required parameters
- [ ] Wrong return type assumption
- [ ] API contract violation (wrong request shape, wrong response parsing)
- [ ] HTTP status code misinterpretation
- [ ] Missing retry/timeout on network calls
- [ ] Missing pagination handling on paginated APIs

### Typing & Contracts
- [ ] Type mismatch (string vs number, int vs float)
- [ ] Wrong interface implementation (missing methods, wrong signatures)
- [ ] Variance issues (covariant/contravariant misuse)
- [ ] Optional/nullable not handled (null reference risk)
- [ ] Union type not fully handled (missing branch)
- [ ] Generic type constraints violated

### Integration Issues
- [ ] Mismatched data formats between services
- [ ] Missing version compatibility checks between services
- [ ] Inconsistent error codes/messages between modules
- [ ] Circular dependencies between modules
- [ ] Missing retry/idempotency on integration calls
- [ ] Webhook/callback handlers missing signature verification

### Version-Specific Issues
- [ ] APIs deprecated or removed in the detected version (cross-ref Phase 4 risk profile)
- [ ] Known bugs in the exact version (check CVEs, issue trackers)
- [ ] Breaking changes between versions not handled
- [ ] Features used that don't exist in the detected version

---

## Security Checklist

### Authentication
- [ ] Weak password requirements / no password policy
- [ ] Missing rate limiting on auth endpoints
- [ ] Plaintext password storage (must be bcrypt/argon2/scrypt)
- [ ] Missing or weak password reset flow
- [ ] Multi-factor authentication not enforced for sensitive operations
- [ ] Session fixation vulnerability
- [ ] Missing account lockout after failed attempts
- [ ] Credentials in URLs or logs
- [ ] Default/placeholder credentials in code

### Authorization & Access Control
- [ ] Missing authorization checks on endpoints/handlers
- [ ] IDOR (Insecure Direct Object Reference): user can access other users' data by ID
- [ ] Missing role/permission checks
- [ ] Privilege escalation paths (user → admin, horizontal escalation)
- [ ] Missing ownership verification before modify/delete
- [ ] Overly permissive CORS configuration
- [ ] Missing CSRF protection on state-changing operations
- [ ] JWT claims not validated (especially role/permissions)

### Input Validation & Injection
- [ ] SQL injection (string concatenation in queries, missing parameterized queries)
- [ ] NoSQL injection
- [ ] Command injection (user input in shell commands)
- [ ] Path traversal (user input in file paths, missing path normalization)
- [ ] XSS: reflected, stored, DOM-based (missing output encoding)
- [ ] Template injection (user input in template engine)
- [ ] SSRF (server-side request forgery: user-controlled URLs)
- [ ] XXE (XML external entity: missing disable of external entities)
- [ ] LDAP injection
- [ ] Missing input validation on all user-facing endpoints
- [ ] Missing input length/size limits
- [ ] Missing content-type validation on uploads
- [ ] Deserialization of untrusted data

### Secrets & Sensitive Data
Scan with redacted secret scanners (e.g., `gitleaks --redact`, `detect-secrets`), files-only/count searches, or key-name inspection; check `.gitignore` and tracked paths without reading literal secret values. Record only key/variable name, secret type, and file:line with `<REDACTED>` in place of any value.

- [ ] Hardcoded secrets (API keys, passwords, tokens) in source code
- [ ] Secrets in config files committed to repo (check tracked paths and `.gitignore` for `.env*`, `config.yml`, etc., without reading values)
- [ ] Secrets in client-side code (exposed to browser)
- [ ] Missing .gitignore for sensitive files
- [ ] Secrets logged in error messages or debug output
- [ ] Sensitive data in URL parameters (logged by proxies/CDNs)
- [ ] Missing data encryption at rest (DB, files, backups)
- [ ] Missing encryption in transit (HTTP instead of HTTPS for internal calls)
- [ ] PII not anonymized in logs/analytics
- [ ] Error messages exposing internal details (stack traces, paths, versions)

### Session & Token Management
- [ ] Session tokens not rotated after login
- [ ] Session tokens not invalidated on logout
- [ ] Overly long session expiration
- [ ] JWT with weak signing algorithm (HS256 with shared secret, "alg: none")
- [ ] JWT not verifying expiration
- [ ] JWT secret too short or hardcoded
- [ ] Refresh tokens not rotated
- [ ] Missing token scope validation
- [ ] Cookies without Secure, HttpOnly, SameSite flags
- [ ] Session data stored in client-accessible storage (localStorage for sensitive data)

### Dependencies
- [ ] Known vulnerable dependencies (run npm audit, safety, pip-audit, cargo audit, etc.)
- [ ] Dependencies with no pinned versions (floating, latest)
- [ ] Declared dependency that no code imports (attack surface; removal is a simplification finding in the SIMPL- family)
- [ ] Dependencies from untrusted sources (non-official registries)
- [ ] Missing dependency license check (license compliance)

### Configuration Security
- [ ] Debug mode / detailed errors enabled in production
- [ ] Missing security headers (CSP, X-Frame-Options, X-Content-Type-Options, HSTS)
- [ ] Insecure TLS configuration (old protocols, weak ciphers, missing cert validation)
- [ ] Missing rate limiting on all public endpoints
- [ ] File permissions too open (world-readable/writable)
- [ ] Container running as root
- [ ] Missing network segmentation / overly permissive firewall rules
- [ ] Admin interfaces exposed publicly without auth
- [ ] Missing request size limits
- [ ] Clickjacking protection missing (X-Frame-Options / CSP frame-ancestors)

### Cryptography
- [ ] Weak hashing (MD5, SHA1 for passwords or security-sensitive data)
- [ ] Weak random number generation (Math.random, random.random for security)
- [ ] Hardcoded IV/nonce for encryption
- [ ] ECB mode for block encryption
- [ ] Custom/rolled crypto instead of standard libraries
- [ ] Missing salt or static salt for hashing
- [ ] Key derivation not using PBKDF2/argon2/bcrypt

### Inter-Service Communication
- [ ] Missing mutual TLS between services
- [ ] Missing API key/token for internal service calls
- [ ] Internal services accessible without auth
- [ ] Missing request signing for webhook handlers
- [ ] Missing replay protection (timestamps, nonces)
- [ ] gRPC/GraphQL endpoints without auth/introspection disabled in prod

### Language/Framework Specific
- [ ] Python: pickle deserialization, yaml.load without SafeLoader, eval/exec, os.system
- [ ] Node.js: eval, child_process exec with user input, prototype pollution, require with user input
- [ ] Go: text/template HTML injection, unchecked type assertions, goroutine leak as DoS vector
- [ ] Java: deserialization gadgets, JNDI injection, SpEL injection, weak TrustManager
- [ ] PHP: file_get_contents with user URL, unserialize, eval, shell_exec, SQL injection patterns
- [ ] Ruby: eval, send, constantize, YAML.load, SQL string interpolation
- [ ] C#: Razor injection, ViewState issues, XML deserialization, Process.Start with user input
- [ ] Detect language/framework from Phase 2 and apply language-specific checks

---

## Simplification Checklists

### Duplication

Function/method level:
- [ ] Same function in different modules doing the same thing, or different names for the same behavior (search by behavior, not name)
- [ ] Functions 80%+ identical (same logic, minor variation in params/names)
- [ ] Utilities reimplementing standard library / framework functionality
- [ ] Multiple implementations of the same algorithm (two date parsers, two formatters, two validators)

Block level:
- [ ] Copy-pasted blocks (5+ lines) appearing in multiple files
- [ ] Conditional blocks repeating the same pattern with different variables
- [ ] try/except blocks handling the same error the same way in multiple places
- [ ] API call patterns (fetch/axios/requests) duplicated across modules

Module level:
- [ ] Multiple utility files (utils.py, helpers.py, common.py, shared.py) with overlapping content
- [ ] Multiple modules implementing the same domain concept (redundant responsibilities)
- [ ] Parallel class hierarchies that could be unified
- [ ] Constants, regex patterns, format strings, or error messages duplicated when they belong in one config

Pre-screen cross-module duplication with `scripts/detect-duplicates.py` and verify its leads by reading both files; the script output is never a finding on its own.

### Unnecessary Abstractions

- [ ] Functions that only call another function (pass-through wrappers); classes that only delegate
- [ ] Manager classes, adapter classes, or factory functions with a single implementation and no variation point
- [ ] Interfaces/abstract classes with a single implementation; strategy patterns where only one strategy is used
- [ ] Generic helpers so abstract they demand more boilerplate than the direct code; builders where a constructor would do
- [ ] Service layers that call the repository and return; controllers that call the service and return
- [ ] Multiple serialization layers transforming data without adding information; config loaders passing through intermediate representations

Deletion test for each suspect: if you delete it and inline its body at the call site, is the code simpler? If yes, it is unnecessary.

### Redundant Dependencies

- [ ] Multiple libraries for the same purpose (requests + httpx, moment + date-fns, lodash + ramda). A migration in progress is a valid reason; flag only when both serve the same purpose in production code.
- [ ] Dev dependencies living in the main dependency group
- [ ] Internal modules that wrap a single external library call and add nothing
- [ ] Internal modules imported by only one other module (candidates to inline)
- [ ] Circular dependencies between modules

Unused dependencies (declared but never imported) are already on the Security checklist; record those there.

### Complex Flows

- [ ] Call chains > 4 levels deep where intermediate levels are pass-throughs
- [ ] Request flows through unnecessary middleware/layers; data transformations through unnecessary intermediate formats
- [ ] Nested conditionals > 3 levels deep; functions with > 10 branches; boolean expressions with > 4 terms
- [ ] God functions handling too many cases (candidates to split by responsibility)
- [ ] State machines that could be simple conditionals; state flags always set together (should be one state)
- [ ] Global mutable state that could be local; optional values that are never actually None/undefined

### Dead Code

Search ALL reference types before flagging. If uncertain, mark `confidence: hypothesis` with a note of what was checked.

Reference types to check:
1. Direct imports (`from module import name`, `import module`)
2. Dynamic imports (`importlib.import_module()`, `__import__()`, `React.lazy(() => import(...))`)
3. String references (`getattr(module, 'name')`, settings strings, URL patterns)
4. Django-specific: `INSTALLED_APPS`, URL `include()`, serializer `Meta.model`, `@receiver` signals, management commands (auto-discovered by file name), template tags, middleware, auth backends, DB routers in settings
5. React/frontend: components referenced by string in routes, dynamic component names
6. Config references: YAML/TOML/JSON/INI files naming module paths
7. Test references: test files importing the code
8. Build references: webpack/vite/rollup configs naming entry points

Categories:
- [ ] Functions/methods never called (verified), classes never instantiated (verified)
- [ ] Constants/variables never read (verified); file-level imports not used
- [ ] Commented-out code blocks (> 3 lines)
- [ ] Files not imported or referenced by anything
- [ ] Feature flags that are never enabled; disabled/bypassed code paths (`if False:`, `if 0:`, `# noqa`)
- [ ] Conditions always true/false (e.g., `if True`); code after `return`/`throw`/`exit`; unreachable except/switch cases

### Inconsistent Patterns

- [ ] Same operation done differently across modules (shared API client in some, raw fetch in others)
- [ ] Error handling: some modules use try/except with one shape, others another, others none
- [ ] Same concept named differently across modules (`userId` vs `user_id` vs `UserID`)
- [ ] File organization: some modules split views/serializers, others combine them
- [ ] Test patterns: factories in some modules, manual setup in others
- [ ] Logging: `logger.info` in some, `print` in others, `console.log` in others
- [ ] Config access: env vars in some, config object in others, hardcoded in others
- [ ] Response formatting: `{data: ...}` envelopes in some endpoints, raw objects in others
- [ ] Validation: schema validation in some, manual checks in others

Consistency rules:
- Flag only patterns genuinely inconsistent within the same project; internal consistency is the goal.
- Do NOT flag a pattern merely because it differs from your preference.
- A pattern the whole project uses is a convention, even if unconventional outside it.

## How to Use

1. Per module: run the checklists for each selected area during Phase 5, plus matching stack packs from `references/stacks/` when detected in Phase 2.
2. Every item produces a finding in the `finding-schema.md` format: file:line evidence, redacted code snippet, confidence label.
3. Cross-module pass after per-module analysis: run duplication, dead code, inconsistent patterns, Web/UI interactive states (when UI exists), and Contract & End-to-End Flow tracing across process/module boundaries.
