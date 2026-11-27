# Frontend System Design: Interview Study Guide

*150 subtopics across 10 categories for Senior Frontend / SDE-2 / SDE-3 interviews. Each entry gives the core idea, the trade-off interviewers probe, and what to say out loud.*

## 01. Rendering Architecture

**CSR vs SSR.** CSR ships a JS shell and renders in the browser (cheap hosting, slow first paint, weak SEO); SSR renders HTML per request on the server (fast first paint, better SEO, higher server cost and TTFB). Choose by content type: dashboards lean CSR, public content leans SSR.

**Static Site Generation (SSG).** HTML is built once at build time and served from a CDN. Fastest and cheapest, but content is stale until rebuild and build time grows with page count. Best for docs, marketing, blogs.

**Incremental Static Regeneration (ISR).** SSG with per-page revalidation: serve the cached page, regenerate in the background after a TTL or on demand. Gives static speed with bounded staleness; know stale-while-revalidate semantics.

**Streaming SSR.** The server flushes HTML in chunks as data resolves instead of waiting for everything. Improves TTFB and perceived speed; pairs with Suspense so slow widgets do not block the shell.

**Hydration.** Attaching event handlers and state to server-rendered HTML so it becomes interactive. Costs main-thread time and duplicates work; mismatches between server and client markup cause errors and re-renders.

**Partial Hydration.** Hydrate only the interactive components, leaving static parts as plain HTML. Cuts JS shipped and time to interactive; the hard part is deciding component boundaries.

**Islands Architecture.** The page is static HTML with isolated interactive islands, each hydrated independently (Astro, Fresh). Great for content-heavy sites; poor fit for highly interconnected app state.

**React Server Components.** Components that run only on the server, send serialized output (no JS for them), and can read data directly. Reduces bundle size and waterfalls; client components are marked explicitly, and the server/client boundary is the key design decision.

**Edge Rendering.** Run rendering at CDN edge locations close to users, lowering latency. Constraints: limited runtime APIs, cold starts, and data that still lives in a distant region, so pair with edge caching or replicated data.

**Critical Rendering Path.** The steps from bytes to pixels: HTML to DOM, CSS to CSSOM, render tree, layout, paint, composite. Optimize by inlining critical CSS, deferring non-critical JS, and avoiding render-blocking resources.

**Reflow and Repaint.** Reflow (layout) recomputes geometry and is expensive; repaint redraws pixels without layout. Avoid layout thrashing (interleaved reads and writes of layout properties); animate `transform` and `opacity` to stay on the compositor.

**Virtual DOM.** An in-memory tree of UI used to compute minimal real-DOM updates. It is a developer-ergonomics win, not magic speed; compiled approaches (Svelte, Solid) skip it.

**Reconciliation.** React diffs the old and new trees using type and `key` heuristics (O(n)). Stable keys preserve state; index keys on reorderable lists cause bugs and wasted work.

**Lazy Rendering.** Defer rendering of off-screen or hidden work: windowing/virtualization for long lists, `IntersectionObserver` for below-the-fold sections, `content-visibility: auto`.

**Suspense Boundaries.** Declarative loading states that wrap async subtrees. Placement controls the user experience: coarse boundaries show one big spinner, fine boundaries cause popcorn loading. Combine with error boundaries.

## 02. Web Performance & Optimization

**Core Web Vitals.** Google's user-centric metrics: LCP (loading), INP (responsiveness), CLS (visual stability). Measure with field data (CrUX, RUM) at the 75th percentile, not just lab Lighthouse runs.

**Largest Contentful Paint (LCP).** Time until the largest above-the-fold element renders; target under 2.5s. Fix with faster TTFB, preloading the hero image, `fetchpriority=high`, and removing render-blocking resources.

**Interaction to Next Paint (INP).** Latency from user input to the next paint, across the whole visit; target under 200ms. Fix by breaking long tasks, deferring non-urgent work, and reducing hydration and handler cost.

**Cumulative Layout Shift (CLS).** Sum of unexpected layout shifts; target under 0.1. Reserve space with width/height or `aspect-ratio`, avoid injecting content above existing content, and handle font swaps.

**Code Splitting.** Split the bundle by route and by heavy component with dynamic `import()` so users download only what they need. Watch for waterfalls; prefetch likely next routes.

**Tree Shaking.** Bundlers drop unused exports from ES modules. Needs static imports, side-effect-free packages (`sideEffects: false`), and avoiding barrel files that defeat it.

**Lazy Loading.** Load images, iframes, routes, and components only when needed (`loading=lazy`, `React.lazy`). Never lazy-load the LCP element.

**Image Optimization.** Use modern formats (AVIF, WebP), responsive `srcset`/`sizes`, correct dimensions, compression, and an image CDN. Images are usually the largest bytes on a page.

**Font Optimization.** Self-host, subset, use WOFF2, preload critical fonts, and pick `font-display` (swap or optional) with size-adjusted fallbacks to limit CLS and FOIT.

**Resource Prioritization.** The browser assigns priorities to requests; steer them with `fetchpriority`, `async`/`defer`, and preload so critical resources win bandwidth over analytics and below-fold assets.

**Preload, Prefetch & Preconnect.** Preload: needed now, high priority. Prefetch: likely needed next navigation, idle priority. Preconnect: open DNS+TCP+TLS early to a known origin. Overuse backfires.

**Bundle Size Optimization.** Audit with a bundle analyzer, replace heavy libraries (moment to date-fns/dayjs), dedupe dependencies, enable compression, and set a performance budget in CI.

**Long Tasks & Main Thread Blocking.** Any task over 50ms blocks input. Break work with `scheduler.yield()`, `requestIdleCallback`, chunking, or move it off-thread.

**Web Workers.** Run CPU-heavy work (parsing, search indexing, image processing) off the main thread. Communication is by message passing with structured clone cost; consider transferables and Comlink.

**Performance Monitoring.** Combine synthetic tests (Lighthouse CI) with Real User Monitoring (web-vitals library, segmented by device, network, geography), alerts on regressions, and performance budgets.

## 03. Frontend Architecture & Scalability

**Monolithic vs Modular Architecture.** A monolith is simple to build and deploy but couples teams and slows builds as it grows. A modular monolith keeps one deploy with enforced internal boundaries, usually the best first step before micro frontends.

**Component-Based Architecture.** UI as composable, encapsulated units with clear props contracts. Prefer composition over inheritance, separate presentational from container logic, and keep components small and testable.

**Micro Frontends.** Independently built and deployed UI slices owned by separate teams. Gains team autonomy; costs consistency, duplicated dependencies, runtime integration complexity, and performance. Justify only at organizational scale.

**Module Federation.** Webpack/Rspack feature that lets separately built apps share modules at runtime. Enables micro frontends and shared libraries; risks include version mismatches and runtime failures when a remote is down.

**Design Systems.** Tokens, components, documentation, and governance that keep UI consistent across products. Success depends on adoption: versioning, contribution model, and accessibility built in.

**Atomic Design.** Atoms, molecules, organisms, templates, pages. A mental model for structuring components by complexity; useful vocabulary, not a rigid folder rule.

**Feature-Based Architecture.** Organize code by feature (`/checkout`, `/profile`) rather than by type (`/components`, `/hooks`). Improves cohesion and ownership; keep shared code in an explicit shared layer.

**Domain-Driven Design.** Model the UI around business domains and bounded contexts with a shared language. Helps separate domain logic from view code and align frontend modules with backend services.

**Monorepo Architecture.** Many packages in one repo (Nx, Turborepo, pnpm workspaces). Easier code sharing and atomic changes; needs build caching, affected-only CI, and ownership rules to scale.

**Shared Component Libraries.** Publish reusable components as versioned packages. Decide on semantic versioning, breaking-change policy, tree-shakable exports, and peer dependencies.

**Dependency Management.** Lockfiles, pinned versions, regular updates (Renovate/Dependabot), dependency audits, and limiting heavy or duplicate packages to keep security and bundle size in check.

**Plugin Architecture.** A stable core with extension points (hooks, registries, slots) so features load as plugins. Define contracts, sandboxing, and lifecycle; think VS Code or Figma.

**Multi-Tenant Frontend Architecture.** One codebase serving many customers with per-tenant theming, config, feature sets, and data isolation. Resolve the tenant early (domain/subdomain), drive behavior from config, and avoid per-tenant forks.

**Feature Flags.** Toggle behavior at runtime for gradual rollouts, A/B tests, and kill switches. Manage flag lifecycle to avoid stale flags, evaluate consistently between server and client, and test both states.

**Architecture Decision Records (ADR).** Short documents capturing a decision, its context, options considered, and consequences. They preserve reasoning for future teammates and make trade-offs reviewable.

## 04. State Management & Data Flow

**Local vs Global State.** Keep state as close to where it is used as possible; lift or globalize only when multiple distant components need it. Global state raises coupling and re-render cost.

**Context API.** Built-in dependency injection for values like theme and auth. Every consumer re-renders when the value changes, so split contexts, memoize values, and avoid it for high-frequency updates.

**Redux Architecture.** Single store, actions, pure reducers, unidirectional flow, with Redux Toolkit as the modern default. Strong for predictability, devtools, and time-travel; heavier than needed for small apps.

**Zustand.** Minimal store with hooks and selector-based subscriptions, no provider boilerplate. Components re-render only for the slice they select; a good middle ground.

**State Normalization.** Store entities by ID in flat maps with references instead of nested copies. Prevents duplication and inconsistent updates; makes updates O(1). Use `normalizr` or entity adapters.

**Derived State.** Compute values from source state instead of storing them (selectors, `useMemo`). Storing derived state invites sync bugs.

**Server State vs Client State.** Server state is remote, async, shared, and can go stale (use React Query/SWR/RTK Query); client state is UI-only and synchronous. Mixing them in one store is a common mistake.

**Cache Management.** Decide keys, stale time, garbage collection time, and what to prefetch. Query libraries give deduplication and background refetch; define freshness per data type.

**Cache Invalidation.** Keep cache correct after mutations: invalidate by key or tag, update the cache directly, or refetch on focus/reconnect. The classic hard problem; be explicit about the strategy.

**Optimistic Updates.** Update the UI immediately, then reconcile with the server response. Requires rollback on failure, handling of out-of-order responses, and clear error feedback.

**State Persistence.** Persist selected state to localStorage, IndexedDB, or cookies. Version and migrate the schema, avoid storing secrets, and rehydrate safely (watch SSR mismatches).

**URL-Based State.** Store filters, sorting, pagination, and tabs in the URL so views are shareable, bookmarkable, and back-button friendly. Single source of truth for navigational state.

**State Synchronization.** Keep state consistent across tabs (BroadcastChannel, storage events), devices, and the server (polling, WebSockets). Decide on conflict resolution: last-write-wins, versioning, or CRDTs.

**Undo/Redo Architecture.** Implement with a command pattern (apply/invert) or immutable state snapshots in history stacks. Trade-off: snapshots are simple but memory-heavy; commands are compact but need inverses. Collaborative undo is much harder.

**State Machines.** Model UI as explicit states and transitions (XState). Eliminates impossible states, makes flows like checkout, auth, and uploads testable, and doubles as documentation.

## 05. API Design & Data Fetching

**REST vs GraphQL.** REST is resource-oriented with simple HTTP caching but can over- or under-fetch; GraphQL lets clients request exact fields in one round trip but complicates caching, authorization, and query cost control. Pick by client diversity and data shape.

**HTTP Methods & Status Codes.** GET (safe, idempotent), POST (create), PUT (replace, idempotent), PATCH (partial update), DELETE (idempotent). Know 2xx, 3xx, 4xx (400, 401, 403, 404, 409, 429), and 5xx semantics and how the UI should react to each.

**API Contract Design.** Define request/response shapes, error format, pagination, and versioning up front (OpenAPI, GraphQL schema, TypeScript types). Contract-first work lets frontend and backend build in parallel, and mock servers unblock the UI.

**Request Lifecycle.** UI event, validation, request (headers, auth), network, server, response, parse, state update, render. Be able to say where loading, error, retry, cancellation (`AbortController`), and caching hook in.

**Pagination.** Offset (simple, jumpable, but drifts and slows on large data) vs cursor/keyset (stable and fast, no random page access). Return total counts only when needed.

**Infinite Scrolling.** Cursor pagination plus an `IntersectionObserver` sentinel. Add list virtualization for memory, scroll position restoration, a fallback load-more button, and accessibility for keyboard and footer access.

**Debouncing.** Delay an action until input pauses (search-as-you-type). Reduces requests; pair with request cancellation so stale responses do not overwrite fresh ones.

**Throttling.** Run an action at most once per interval (scroll, resize, mouse move). Choose leading vs trailing edge based on whether you need immediate feedback.

**Request Deduplication.** Collapse identical in-flight requests into one (React Query, SWR, a shared promise map). Saves bandwidth and prevents inconsistent duplicate responses.

**Retry Mechanisms.** Retry only idempotent or idempotency-keyed requests, with exponential backoff and jitter, a max attempt cap, and respect for `Retry-After`. Never blindly retry 4xx errors.

**Error Handling.** Classify errors (network, 4xx, 5xx, validation), show actionable messages, offer retry, keep partial UI usable, and log to monitoring. Use a consistent error envelope from the API.

**API Caching.** HTTP caching (`Cache-Control`, `ETag`, `stale-while-revalidate`), CDN caching, and client caches. Decide per endpoint what is public, private, and how fresh it must be.

**WebSockets.** Full-duplex persistent connection for real-time, bidirectional data (chat, collaboration). Handle reconnection with backoff, heartbeats, message ordering, auth, and scaling the server side.

**Server-Sent Events (SSE).** One-way server-to-client stream over HTTP with automatic reconnect and event IDs. Simpler than WebSockets for feeds, notifications, and LLM token streaming; limited to text and one direction.

**Optimistic API Updates.** Send the mutation and show the result immediately, rolling back on error. Use client-generated IDs and idempotency keys, and reconcile with the server's canonical response.

## 06. Frontend Security

**Same-Origin Policy.** Browsers isolate documents by scheme, host, and port, restricting cross-origin reads of data and DOM. It is the base that CORS selectively relaxes.

**Cross-Origin Resource Sharing (CORS).** Server headers (`Access-Control-Allow-Origin`, etc.) tell the browser which origins may read responses. Know simple vs preflighted requests, credentials mode, and that CORS protects browsers, not servers.

**Cross-Site Scripting (XSS).** Attacker-injected script runs in your origin (stored, reflected, DOM-based). Defend with output encoding, framework auto-escaping, avoiding `dangerouslySetInnerHTML`/`innerHTML`, sanitizing HTML (DOMPurify), Trusted Types, and CSP.

**Cross-Site Request Forgery (CSRF).** A malicious site triggers authenticated requests using the victim's cookies. Defend with SameSite cookies, CSRF tokens, origin checks, and requiring custom headers.

**Content Security Policy (CSP).** Response header limiting where scripts, styles, and other resources may load from. Use nonces or hashes instead of `unsafe-inline`, start in report-only mode, and monitor violations.

**Clickjacking.** Attacker frames your site and tricks clicks. Prevent with `frame-ancestors` in CSP (or `X-Frame-Options`) and confirm sensitive actions.

**Authentication vs Authorization.** Authentication proves who you are; authorization decides what you may do. Client-side checks are UX only; enforcement must be on the server.

**JWT Authentication.** Signed, self-contained tokens for stateless auth. Keep them short-lived, validate signature, expiry, and audience server-side, and plan for revocation since stateless tokens cannot be recalled easily.

**OAuth 2.0.** Delegated authorization framework. Know Authorization Code flow with PKCE (the standard for SPAs and mobile), scopes, and why the implicit flow is deprecated.

**OpenID Connect.** An identity layer on OAuth 2.0 that adds the ID token and user info, giving standardized login (Sign in with Google). OAuth answers access; OIDC answers who the user is.

**Secure Cookie Management.** Set `HttpOnly`, `Secure`, `SameSite`, scoped `Domain`/`Path`, and appropriate lifetimes. HttpOnly cookies keep tokens away from JavaScript.

**Token Storage Strategies.** localStorage is exposed to XSS; HttpOnly cookies resist XSS but need CSRF defenses. A common pattern: short-lived access token in memory plus refresh token in an HttpOnly cookie, or a backend-for-frontend (BFF).

**HTTPS & TLS.** Encrypts and authenticates traffic. Enforce HTTPS, enable HSTS, avoid mixed content, and keep certificates managed and renewed.

**Input Validation & Sanitization.** Validate on the client for UX and on the server for security; allow-list formats, encode output by context, and sanitize rich text. Never trust client data.

**Dependency Security.** Supply-chain risk from npm packages. Run `npm audit`, use lockfiles, pin and review updates, enable Dependabot or Snyk, use Subresource Integrity for CDN scripts, and minimize dependencies.

## 07. Browser & UI Architecture

**Browser Architecture.** Multi-process model: browser process, renderer processes per site, GPU process, network service. Gives isolation and security, with memory trade-offs.

**DOM & CSSOM.** The DOM is the parsed document tree; the CSSOM is the parsed style tree. Both are needed to build the render tree, which is why CSS is render-blocking.

**JavaScript Runtime.** Engine (V8) with call stack, heap, and host APIs (timers, fetch, DOM). JS is single-threaded per realm, so long work blocks the UI.

**Event Loop.** Runs the call stack, then drains the microtask queue (promises, `queueMicrotask`) before taking the next macrotask (timers, I/O, events), with rendering opportunities between tasks. Classic output-order questions test this.

**Browser Rendering Pipeline.** Style, layout, paint, layer, composite. Properties that trigger only compositing (`transform`, `opacity`) are cheapest; know which CSS changes trigger layout vs paint.

**Event Propagation.** Capture phase (down), target, bubble phase (up). Control with `stopPropagation`, `preventDefault`, and the `capture` option; passive listeners improve scroll performance.

**Event Delegation.** Attach one listener on a parent and handle children via `event.target`. Saves memory and handles dynamic elements; be careful with events that do not bubble.

**Shadow DOM.** Encapsulated DOM and style scope for components. Prevents style leakage; styling from outside needs CSS custom properties, `::part`, or slots.

**Web Components.** Custom elements, Shadow DOM, and templates as a native, framework-agnostic component model. Good for design systems used across frameworks; SSR and state sharing are harder.

**Virtual DOM.** (See Rendering Architecture.) In browser-architecture questions, emphasize that it batches and minimizes real DOM mutations, and that direct DOM access is the actual cost.

**Responsive Design.** Mobile-first CSS, fluid units, media and container queries, responsive images, and touch-friendly targets. Test across breakpoints and input types.

**CSS Layout Systems.** Flexbox for one-dimensional layouts, Grid for two-dimensional, plus positioning and normal flow. Know when each fits and avoid float hacks.

**Browser Storage APIs.** Cookies (sent with requests, \~4KB), localStorage/sessionStorage (sync, \~5MB, strings), IndexedDB (async, large, structured), Cache API. Pick by size, sync vs async, and security.

**Service Workers.** A programmable network proxy that runs off the main thread, enabling offline support, caching strategies (cache-first, network-first, stale-while-revalidate), push, and background sync. Cover lifecycle and update handling.

**Accessibility (WCAG).** Semantic HTML first, ARIA only when needed, keyboard navigation, focus management, color contrast, alt text, and screen reader testing. Frame it against WCAG principles: perceivable, operable, understandable, robust.

## 08. Networking & Infrastructure

**DNS Resolution.** Browser cache, OS cache, resolver, root, TLD, authoritative server. Reduce latency with `dns-prefetch`, preconnect, fewer origins, and sensible TTLs.

**TCP/IP Fundamentals.** Reliable ordered delivery via handshake, congestion control, and retransmission. Head-of-line blocking at the TCP layer motivates HTTP/3.

**TLS Handshake.** Negotiates keys and verifies certificates before data flows. TLS 1.3 cuts round trips; session resumption and 0-RTT reduce repeat cost.

**HTTP/1.1 vs HTTP/2 vs HTTP/3.** HTTP/1.1: limited parallel connections. HTTP/2: multiplexing and header compression over one TCP connection. HTTP/3: QUIC over UDP, removing transport head-of-line blocking and speeding up connection setup.

**CDN Architecture.** Distributed edge caches serve static assets near users, absorb traffic, and offload origin. Design cache keys, TTLs, purge strategy, and origin shielding.

**Edge Computing.** Run logic (auth, redirects, personalization, A/B tests) at the edge for low latency. Mind runtime limits and data locality.

**Reverse Proxy.** Sits in front of servers to route, terminate TLS, cache, compress, and rate-limit (Nginx, Envoy). Hides origin topology.

**Load Balancing.** Distribute requests across instances (round robin, least connections, consistent hashing) with health checks and failover. Know L4 vs L7 and sticky sessions.

**Caching Layers.** Browser, service worker, CDN, reverse proxy, application, database. Each layer has its own invalidation story; design them together.

**Browser Caching.** `Cache-Control` (`max-age`, `immutable`, `no-store`), `ETag`/`If-None-Match`. Fingerprint static assets with content hashes and cache them for a year, while keeping HTML short-lived.

**Compression (Gzip/Brotli).** Brotli compresses text assets better than gzip (precompress static files at high level, dynamic at lower). Do not compress already-compressed formats like images.

**Content Delivery Optimization.** Combine CDN, HTTP/2 or 3, compression, image optimization, resource hints, and minimizing third-party scripts to reduce bytes and round trips.

**Service Workers & Offline Support.** Precache the app shell, runtime-cache data, queue writes for background sync, and show clear offline UI. Decide conflict handling on reconnect.

**WebSockets Networking.** Persistent connections need sticky or stateless routing, connection limits, heartbeats, backpressure, and a pub/sub backbone (Redis, Kafka) to scale across servers.

**Network Failure Handling.** Timeouts, retries with backoff, offline detection (`navigator.onLine` is unreliable), request queues, graceful degradation, and clear user feedback.

## 09. Testing & Reliability

**Unit Testing.** Test small pure units (functions, hooks, reducers) in isolation. Fast and precise but cannot prove pieces work together.

**Integration Testing.** Verify several units working together (component plus store plus mocked API). Often the best value-for-effort layer for UIs.

**End-to-End Testing.** Drive a real browser through full user flows. Highest confidence but slowest and flakiest; reserve for critical paths.

**Component Testing.** Render a component in isolation and assert behavior the way users interact (React Testing Library, Storybook). Query by role and text rather than implementation details.

**Visual Regression Testing.** Compare screenshots against baselines (Chromatic, Percy, Playwright snapshots) to catch unintended UI changes. Manage flakiness from fonts, animations, and dynamic data.

**Snapshot Testing.** Serialize output and compare against a stored snapshot. Cheap to write but brittle and easy to rubber-stamp; use sparingly and keep snapshots small.

**Jest.** Mature test runner with built-in mocking, assertions, and coverage. Know fake timers, module mocks, and jsdom environment limits.

**Vitest.** Vite-native, Jest-compatible runner with fast watch mode and native ESM and TypeScript support. A strong default for Vite projects.

**Playwright.** Cross-browser E2E (Chromium, Firefox, WebKit) with auto-waiting, tracing, parallelism, network interception, and multiple contexts for multi-user scenarios.

**Cypress.** E2E tool running inside the browser with a great debugging UI and time-travel; historically more limited for multi-tab and cross-browser use than Playwright.

**Mocking & Test Doubles.** Stubs, mocks, spies, fakes. Mock at the network boundary (MSW) rather than internals so tests stay realistic and refactor-safe.

**Error Boundaries.** React components that catch render errors in their subtree and show a fallback. They do not catch event handlers or async errors; place them at route and widget level.

**Error Tracking.** Capture exceptions with stack traces, source maps, release tags, user and breadcrumb context (Sentry). Alert on new and regressing issues, and scrub PII.

**Logging & Monitoring.** Structured client logs, sampling, RUM, and dashboards for error rate, latency, and Web Vitals. Define SLOs and alerts tied to user impact.

**Feature Rollouts & Rollbacks.** Canary and percentage rollouts behind flags, monitored by error and performance metrics, with fast rollback (flag off or redeploy previous build). Keep API compatibility so old clients keep working.

## 10. Real-World Frontend System Design

*Use this framework for every problem: 1) clarify requirements and scale, 2) sketch architecture and components, 3) define data model and API, 4) cover state, rendering, and performance, 5) address edge cases, accessibility, security, and failure modes, 6) state trade-offs.*

**Design WhatsApp Web.**

**Design Instagram Feed.**

**Design YouTube.**

**Design Netflix.**

**Design Google Docs.**

**Design Twitter/X.**

**Design Google Search.**

**Design an E-commerce Platform.**

**Design a Chat Application.**

**Design a Notification System.**

**Design a Real-Time Dashboard.**

**Design a Video Streaming Platform.**

**Design a File Upload System.**

**Design an Infinite Scroll Feed.**

**Design a Collaborative Whiteboard.**
