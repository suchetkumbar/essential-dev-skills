---
name: web-vitals-and-bundle-surgeon
description: "Frontend performance, bundle optimization, and Core Web Vitals engineering system enforcing strict LCP (< 1.8s), INP (< 100ms), CLS (0.00), and initial JS payload (< 100 KB gzipped) budgets across Next.js, React, Vite, and vanilla web apps. Eliminates barrel-file bloat, hydration waterfalls, layout shifts, unoptimized hero media, main-thread blocking tasks, font FOIT/FOUT shifts, and heavy motion/3D bundle leaks. Use whenever building, auditing, refactoring, or debugging slow page loads, large JavaScript bundles, Core Web Vitals regressions, rendering bottlenecks, or asset delivery pipelines—even if the user does not name the skill."
---

# Web Vitals & Bundle Surgeon (Frontend Performance System)

This skill enforces deterministic runtime speed, zero layout shift, and surgical JavaScript bundle discipline so high-craft interfaces (including rich motion, 3D scenes, and data-dense apps) load instantaneously and respond within a single frame.

- **Zero wrapper bloat:** Apply optimizations directly using native browser primitives (`<link rel="preload">`, `content-visibility`, `IntersectionObserver`, `requestIdleCallback`), framework-native primitives (`next/image`, `next/font`, `React.lazy`, `Suspense`), and clean bundler tree-shaking without adding runtime telemetry bloat.
- **Complete performance specification:** Exact budgets, surgical refactoring rules, and failure-mode fixes live in [Operations Reference](#operations-reference) and [Core Web Vitals & Bundle Matrix](#core-web-vitals--bundle-matrix).

## Workflow

1. **Audit budgets and critical rendering path first.**
   - Inspect `package.json`, bundler config (`next.config.*`, `vite.config.*`), entry routes, and above-the-fold DOM before writing or refactoring code.
   - Identify the exact **LCP element** (hero image, video poster, or display heading), total initial JS chunks, synchronous third-party scripts, and un-sized media containers.
2. **Eliminate bundle bloat and sequential fetch waterfalls.**
   - Strip barrel-file imports (`index.ts` re-exports), replace heavy utility libraries with native APIs or micro-alternatives, and code-split below-the-fold islands (`Spline`, `WebGL2`, charts, rich editors, modals) behind dynamic imports and viewport triggers.
   - Parallelize independent data requests (`Promise.all`) and push initial data fetching to the server or edge so the client never renders empty loading spinners for core content.
3. **Lock down LCP, CLS, and Font stability.**
   - Preload the LCP asset with `fetchpriority="high"`, serve responsive AVIF/WebP formats, forbid `loading="lazy"` on above-the-fold media, reserve explicit `width`/`height` or `aspect-ratio` on every visual slot, and pair `next/font` or metric-matched `size-adjust` fallbacks to guarantee `CLS = 0.00`.
4. **Protect the main thread for `< 100ms` INP.**
   - Break up tasks exceeding `50ms` (`scheduler.yield()` / `setTimeout`), virtualize lists over `50` items, debounce expensive search/filter handlers, and isolate heavy computation in Web Workers.
5. **Run the self-check checklist before reporting.**
   - Verify every item in [Delivery Gate Checklist](#delivery-gate-checklist-run-before-reporting) passes, confirm zero regressions in visual fidelity or interactivity, and summarize measurable improvements.

## Mandatory Guardrails

- **Hard quantitative budgets:** Initial route JS `<= 100 KB` gzipped (`<= 140 KB` if 3D/WebGL is strictly required on the hero), `LCP < 1.8s`, `INP < 100ms`, `CLS = 0.00`, and zero synchronous third-party `<script>` tags in `<head>`.
- **Never lazy-load the LCP element:** Above-the-fold hero images, posters, and critical fonts must never carry `loading="lazy"` or wait on client-side JS hydration to become discoverable in the initial HTML document.
- **Zero barrel-file leaks:** Never import icons, components, or utilities from top-level barrel entrypoints that defeat tree-shaking (e.g., `import { Icon } from 'lucide-react'` in un-optimized bundlers or internal `components/index.ts` re-exporting heavy modules).
- **Main-thread 50ms ceiling:** Never run synchronous JSON parsing of large payloads, heavy array sorting/filtering, or DOM layout thrashing (`getBoundingClientRect` inside loops) on the main thread during user input.

---

## Operations Reference

### A. Bundle Surgery & Code-Splitting Discipline

1. **Tree-Shaking & Barrel-File Eradication:**
   - Configure `"sideEffects": false` in `package.json` (preserving CSS entries `["*.css"]`) and configure `optimizePackageImports` in Next.js or direct deep imports in Vite so unused icons, date helpers, and UI primitives never ship to the browser.
   - Audit dependencies for oversized culprits (`moment`, `lodash`, full `aws-sdk`, un-split `three`) and replace them with native `Intl`, targeted `lodash-es/<fn>`, or modular imports.
2. **Islands & Viewport-Gated Hydration:**
   - Dynamically import heavy client-only modules (`@splinetool/react-spline`, `gsap` below-the-fold stages, `recharts`, `monaco-editor`, rich modals) with `ssr: false` and mount them only when an `IntersectionObserver` (`rootMargin: '200px'`) signals proximity.
   - Keep static marketing copy, footers, pricing tables, and navigation shells as zero-JS Server Components or static HTML wherever possible.
3. **Third-Party Script Quarantine:**
   - Load analytics, chat widgets, and heatmaps exclusively after initial hydration (`strategy="lazyOnload"` or `requestIdleCallback`) or inside a Web Worker (`Partytown`), banning blocking `<script>` tags in `<head>`.

### B. Largest Contentful Paint (`LCP < 1.8s`) Optimization

4. **HTML-Discoverable LCP Asset:**
   - Ensure the LCP image or video poster exists directly in the server-rendered HTML `<img>` or `<link rel="preload" as="image">` tag—never injected solely via CSS `background-image` buried in external stylesheets or client-side state.
   - Attach `fetchpriority="high"` and `decoding="sync"` (or `async` without lazy loading) to the single primary LCP element, while explicitly setting `fetchpriority="low"` and `loading="lazy"` on below-the-fold media.
5. **Modern Media Encoding & Responsive Sizing:**
   - Serve `AVIF` with `WebP` fallback using `srcset` and accurate `sizes` attributes so mobile viewports never download `2560px` desktop hero assets.
   - For scroll-scrubbed canvas sequences or background videos, display an immediate `< 40 KB` AVIF/WebP static poster frame on first paint and stream remaining frames after `window.load`.
6. **Early Connection & TTFB Hygiene:**
   - Emit `<link rel="preconnect" crossorigin>` for critical CDN/API origins (maximum `2–3` domains to avoid socket contention), enable Brotli/Zstd compression, and apply `Cache-Control: public, max-age=31536000, immutable` on content-hashed static assets.

### C. Cumulative Layout Shift (`CLS = 0.00`) Prevention

7. **Intrinsic Geometry Reservation:**
   - Declare explicit `width` and `height` attributes or CSS `aspect-ratio` containers on every `<img>`, `<video>`, `<canvas>`, `<iframe>`, and ad/embed slot before media bytes arrive.
   - Reserve exact fixed heights for asynchronous banners, cookie notices, skeletons, and dynamic search results so content below never jumps on hydration.
8. **Zero-Shift Font Loading (`FOIT`/`FOUT` Elimination):**
   - Self-host WOFF2 variable fonts (subsetted to required character ranges) and preload only the `1–2` above-the-fold weights (`Regular` and `Medium`/`Semibold`).
   - Use `font-display: swap` paired with metric-matched fallback overrides (`size-adjust`, `ascent-override`, `descent-override`, `line-gap-override` or `next/font`) so fallback text occupies the exact pixel box of the web font.
9. **Compositor-Only Transitions:**
   - Never animate `height`, `width`, `top`, `left`, `padding`, `margin`, or `border-width` during page load or interaction; drive all reveals and layout states exclusively via `transform` and `opacity`.

### D. Interaction to Next Paint (`INP < 100ms`) & Runtime Execution

10. **Yielding Long Tasks & Chunked Work:**
    - Break synchronous initialization, analytics flushing, and batch state updates exceeding `50ms` using `await scheduler.yield()` (with `setTimeout(resolve, 0)` fallback) so urgent pointer and keyboard events paint immediately.
11. **Input-Responsive State & Virtualization:**
    - Separate urgent visual input feedback (typing in an `<input>`, toggling a switch) from expensive downstream filtering/rendering using `startTransition` / `useDeferredValue` or debounced handlers (`150–250ms`).
    - Virtualize any table, feed, or dropdown rendering `> 50` DOM nodes (`@tanstack/react-virtual`) and apply `content-visibility: auto; contain-intrinsic-size: auto 500px;` to long off-screen page sections.
12. **Zero Layout Thrashing & Passive Listeners:**
    - Batch all DOM geometric reads (`offsetHeight`, `getBoundingClientRect`) before any DOM style writes to prevent forced synchronous reflows.
    - Register all `scroll`, `wheel`, and `touchmove` listeners with `{ passive: true }` and offload heavy data parsing, CSV/image processing, or search indexing to dedicated Web Workers.

### E. Network, Caching & Hydration Architecture

13. **Waterfall Elimination:**
    - Colocate parallel data queries at the route boundary (`Promise.all`) instead of nested child components firing sequential `useEffect` fetches after parent hydration.
    - Prefetch likely next-route chunks and data on link hover/focus (`pointerenter`) rather than flooding the network with eager prefetching of every footer link on mobile connections.

---

## Core Web Vitals & Bundle Matrix

| # | Bottleneck / Metric | Target Budget | Root Cause | Mandatory Surgical Fix |
| :--- | :--- | :--- | :--- | :--- |
| **1** | **Initial JS Bundle** | `<= 100 KB` gzipped | Barrel files, un-split libs, client-rendered static UI | Deep imports, `"sideEffects": false`, Server Components, dynamic islands |
| **2** | **LCP (Hero Paint)** | `< 1.8s` | Lazy-loaded hero, CSS background image, un-sized PNG | HTML `<img>` + `fetchpriority="high"` + `<link rel="preload">` + AVIF/WebP |
| **3** | **CLS (Visual Stability)** | `0.00` | Un-sized media, late font swap, injected banners | Explicit `aspect-ratio`, `size-adjust` font metrics, reserved skeleton slots |
| **4** | **INP (Input Latency)** | `< 100ms` | Long JS tasks (`> 50ms`), heavy re-renders, sync handlers | `scheduler.yield()`, `startTransition`, Web Workers, list virtualization |
| **5** | **3D / Motion Payload** | `0 KB` blocking FCP | Eager Spline/Canvas/WebGL2 mounts on initial bundle | Static `< 40 KB` poster + `IntersectionObserver` lazy dynamic import |
| **6** | **Web Fonts** | `<= 2` files (`< 60 KB`) | Multi-weight un-subsetted fonts blocking text paint | Self-hosted subsetted WOFF2 + `font-display: swap` + metric overrides |
| **7** | **Fetch Waterfalls** | `1` parallel round-trip | Sequential `useEffect` chains in nested components | Route-level `Promise.all` server fetching + Suspense streaming |
| **8** | **Off-Screen DOM** | `< 1,500` active nodes | Rendering 500+ cards/rows upfront on initial mount | `@tanstack/react-virtual` + `content-visibility: auto` on below-fold sections |
| **9** | **Layout Thrashing** | `0` forced reflows | Interleaved DOM reads/writes inside scroll/resize loops | Read-then-write batching + `requestAnimationFrame` + passive listeners |
| **10** | **Third-Party Scripts** | `0ms` TBT impact | Synchronous analytics/widgets in document `<head>` | Defer to `requestIdleCallback` / `lazyOnload` or isolate in Web Worker |

---

## Delivery Gate Checklist (run before reporting)

- [ ] **Bundle Budget (`<= 100 KB` gzipped):** Zero barrel-file leaks, unused dependencies stripped, and all heavy 3D/Canvas/chart/editor modules dynamically imported behind viewport triggers
- [ ] **LCP (`< 1.8s`):** Primary hero image/poster is server-rendered in HTML with `fetchpriority="high"`, responsive AVIF/WebP `srcset`, and zero `loading="lazy"` attribute
- [ ] **CLS (`0.00`):** Every image, video, canvas, embed, and async container has explicit dimensions/aspect ratios, and web fonts use `font-display: swap` with metric-matched fallbacks
- [ ] **INP (`< 100ms`):** No synchronous main-thread tasks exceed `50ms`, large lists (`> 50` items) are virtualized, scroll/touch listeners are `{ passive: true }`, and DOM reads/writes are batched
- [ ] **Network & Third-Party Hygiene:** Data fetches execute in parallel without client waterfalls, static assets carry immutable cache headers, and zero third-party scripts block initial render