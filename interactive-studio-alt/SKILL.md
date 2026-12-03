---
name: interactive-studio
description: "Full-stack web motion and interactive engineering system replacing Interactive Studio (Spline Control, Motion Flow, and Aura Suite). Implements scroll-driven 3D Spline choreography, Apple-style scroll-scrubbed video and canvas sequences, Lenis smooth scrolling, custom scrollbars and selection markers, physics/WebGL cursors, procedural grain/grid overlays, zero-dependency GSAP split-text animations, magnetic UI controls, and interactive WebGL2 fluid shaders. Use whenever building high-craft landing pages, 3D scroll experiences, scroll-controlled product reveals, kinetic typography, custom cursors, or tactile web motion in React, Next.js, or vanilla web projects—even when the user does not name the skill."
---

# Interactive Studio (Code-First Motion System)

This skill replaces Interactive Studio's three no-code apps (**Spline Control**, **Motion Flow**, and **Aura Suite**) with deterministic, 60fps open-source code built on **GSAP + ScrollTrigger**, **Lenis**, **Spline Runtime**, **HTML5 Canvas**, and **WebGL2**.

- **Zero paid plugin dependencies:** Club GSAP plugins (`SplitText`, `ScrollSmoother`) and external third-party SaaS injectors are banned. Build lightweight DOM text splitters and use `lenis` + `gsap`.
- **Complete module specs:** Exact architectural rules, presets, and parameters live in [Operations Reference](#operations-reference) and [Preset Reference](#preset-reference). Read the target module before writing code.

## Workflow

1. **Inspect stack and assets first.**
   - Check the framework (`Next.js App Router`, `React/Vite`, or `Vanilla HTML/TS`) and `package.json`. Install only required packages: `gsap` and `lenis` for core motion/scroll; `@splinetool/runtime` (plus `@splinetool/react-spline` in React) only when 3D scenes are needed.
   - Audit media assets (`.splinecode` URLs, `.mp4`/`.mov` videos, or image sequences) before selecting Canvas Sequence mode vs. All-Intra Video mode.
2. **Initialize the root polish layer (Aura Suite Foundation).**
   - Mount `Lenis` synchronized to `gsap.ticker` and `ScrollTrigger.update` at the root layout.
   - Define custom scrollbar, `::selection` marker, and `prefers-reduced-motion` rules in global CSS.
   - Mount global viewport overlays and custom cursors once at the app root with `pointer-events: none`.
3. **Build focal scroll stages one section at a time.**
   - Build the hero stage first, verify pinning, scrub response, and responsive behavior, then build subsequent sections.
   - Never mount multiple heavy WebGL/Spline or full-screen Canvas scrubbers inside the same active viewport simultaneously.
4. **Layer kinetic typography and micro-interactions.**
   - Apply split-text entrance and scrub reveals to headings and editorial statements.
   - Attach `[data-magnetic]` and `[data-cursor-text]` attributes to primary CTAs, media cards, and interactive controls.
5. **Run the self-check checklist before finishing.**
   - Verify every item in [Checklist](#checklist-run-before-reporting), fix lifecycle leaks or layout shifts, then summarize what was built.

## Mandatory Guardrails

- **GPU-only animation properties:** Animate exclusively `transform` (`translate3d`, `scale`, `rotate`), `opacity`, and `clip-path`. Never animate `top`, `left`, `width`, `height`, `padding`, or `margin`.
- **Strict lifecycle cleanup:** Wrap every GSAP tween and `ScrollTrigger` in `gsap.context(..., scopeRef)` and call `ctx.revert()` on unmount. Disconnect all `IntersectionObserver` and `ResizeObserver` instances on teardown.
- **Reduced motion compliance:** Gate scroll choreography, smooth scroll, and shaders inside `gsap.matchMedia()` checking `(prefers-reduced-motion: no-preference)`. Render final legible states immediately when reduced motion is active.
- **Device & GPU protection:** Disable custom cursors on `@media (hover: none), (pointer: coarse)`. Cap 2D `<canvas>` DPR at `2` and full-screen WebGL shaders at `1.5`. Pause render loops when off-screen or when `document.hidden` is true.
- **Asset payload ceiling:** Keep preloaded scroll-sequence image sets under **8 MB** total (WebP quality `75–82`) and lazy-load below-the-fold Spline scenes.

## Operations Reference

### 1. Spline Control (Scroll-Driven 3D Choreography)

Replaces Interactive Studio's **Spline Control** app for `.splinecode` scenes.

- **Scene & Object Binding:** Render via `@splinetool/react-spline` or `@splinetool/runtime`. Resolve target meshes or groups inside `onLoad(splineApp)` using `splineApp.findObjectByName(name)`. Never mutate internal scene arrays directly.
- **Multi-Chapter Transform Scrubbing:** Place a `sticky top-0 h-screen` viewport inside a `300vh–500vh` scroll container. Bind a GSAP timeline (`scrub: 1.1`) to animate `obj.position` (`x, y, z`), `obj.rotation` (convert degrees to radians via `deg * Math.PI / 180`), and `obj.scale` (`x, y, z`) across normalized progress checkpoints (`0` to `1`).
- **Spline Variable & Material Control:** Drive numeric or boolean Spline scene variables continuously on scroll via `splineApp.setVariable(name, value)` for dynamic lighting, material morphs, or opacity transitions.
- **Scroll-Threshold Event Triggers:** Fire Spline state transitions at exact scroll checkpoints using `ScrollTrigger` callbacks (`onEnter`, `onLeaveBack`) calling `splineApp.emitEvent(type, objectName)` (`mouseDown`, `mouseHover`, `start`) and `splineApp.emitEventReverse(...)`.
- **Damped Pointer Parallax:** Layer subtle mouse-tilt on a wrapper group using `gsap.quickTo` without conflicting with scroll-driven object transforms.
- **Loading Poster & Off-Screen GPU Suspension:** Display a static fallback poster until `onLoad` fades the canvas in. Observe the container with `IntersectionObserver` (`rootMargin: '150px'`) to call `splineApp.stop()` off-screen and `splineApp.play()` upon re-entry.

### 2. Motion Flow (Apple-Style Scroll-Scrubbed Video)

Replaces Interactive Studio's **Motion Flow** app for bidirectional scroll-controlled video and product reveals.

- **Canvas Image Sequence (Preferred Mode):** Convert source videos into sequential WebP frames via FFmpeg (`fps=30`, `scale=1920:-1:flags=lanczos`, `-c:v libwebp -quality 80`). Render onto a DPR-scaled `<canvas>` (`alpha: false`) using `object-fit: cover` or `contain` math driven by a GSAP `ScrollTrigger` (`scrub: 0.45`) over a `350vh–450vh` container.
- **Two-Phase Preloader & Nearest-Frame Fallback:** Load frame `0` plus every 6th keyframe immediately on mount for instant scrub responsiveness, then backfill intermediate frames on idle (`150ms` delay). If the user scrubs to an unloaded index, draw the nearest completed frame rather than blanking the canvas.
- **All-Intra Keyframe `<video>` (Single-File Fallback):** When single-file MP4 delivery is required, re-encode with all-intra keyframes via FFmpeg (`-g 1 -keyint_min 1 -c:v libx264 -crf 20 -pix_fmt yuv420p -movflags +faststart -an`) so `video.currentTime` seeks instantaneously in reverse without codec keyframe stalls.
- **Synchronized Chapter HUD:** Overlay absolute-positioned story callouts (`left`, `center`, or `right` aligned) inside the sticky viewport, fading each chapter in (`autoAlpha: 0 -> 1`, `y: 28 -> 0`) and out (`autoAlpha: 1 -> 0`, `y: 0 -> -24`) across its `[start, end]` normalized scroll window.

### 3. Aura Suite (Detailing, Cursors, Overlays, Text & WebGL Fluid)

Replaces all four tabs of Interactive Studio's **Aura Suite** plus its interactive **WebGL Fluid Simulation**.

- **Website Detailing (Smooth Scroll, Scrollbar & Selection):**
  - Initialize `Lenis` (`lerp: 0.08–0.1`, `smoothWheel: true`) at the root, forward `lenis.on('scroll', ScrollTrigger.update)`, drive `lenis.raf(time * 1000)` inside `gsap.ticker.add`, and set `gsap.ticker.lagSmoothing(0)`.
  - Style custom scrollbars (`6px` width/height, rounded pill thumb via `::-webkit-scrollbar` and `scrollbar-width: thin`) and brand highlight markers (`::selection` background and foreground tokens).
- **Interactive Cursor Systems:**
  - Mount a fixed `pointer-events: none` cursor layer (`z-index: 9999`, hidden on coarse/touch pointers) driven exclusively by `gsap.quickTo` (`duration: 0.08` for inner dot, `0.28` for outer follower) with zero React state updates per frame.
  - Support four cursor modes: `ring-follower` (dot + lagged ring), `blend-invert` (`mix-blend-difference` disc), `label-pill` (expands to `2.6x` on `[data-cursor-text]` elements to render action labels like `VIEW` or `DRAG`), and `webgl-ribbon` (2D/WebGL fading pointer trail).
- **Magnetic & Tactile Micro-Interactions:**
  - Attach pointer listeners to `[data-magnetic]` buttons and cards to translate toward pointer offset from element center (`offset * 0.32`) via `quickTo`, snapping back on `pointerleave` with `elastic.out(1, 0.4)`. Pair with subtle media zoom (`scale: 1.04`) on hover.
- **Full-Page Visual Overlays:**
  - Mount a fixed, `pointer-events: none` atmospheric layer (`z-index: 9990`) supporting four presets: `static-noise` (inline fractal-noise SVG tile at `opacity: 0.04–0.05` with `mix-blend-overlay`), `pixel-grid` (`24px` radial dot matrix), `scanlines` (`1px`/`3px` repeating horizontal scanlines), and `vignette` (radial edge darkening).
- **Zero-Dependency GSAP Text Animations:**
  - Split target text into accessible DOM spans (`aria-label` on the heading/paragraph, `aria-hidden="true"` on inner `overflow: hidden` word/character masks) and execute any of five presets (see [Preset Reference](#preset-reference)).
- **Interactive WebGL2 Fluid & Shader Backgrounds:**
  - Render ambient fluid ripples and domain-warped gradients on a WebGL2/WebGL `<canvas>` using fractional Brownian motion (`fbm`) driven by `u_time`, `u_resolution`, damped `u_mouse` ripple coordinates, and three brand color uniforms (`u_c1`, `u_c2`, `u_c3`). Cap DPR at `1.5` and suspend `requestAnimationFrame` when off-screen or `document.hidden` is true.

## Preset Reference

### Aura Text Presets

| Preset | ScrollTrigger / Trigger | Transform & Opacity Mechanics | Timing / Scrub |
| :--- | :--- | :--- | :--- |
| `masked-lines-rise` | Enter (`top 86%`, `once: true`) | Words inside `overflow: hidden` masks animate `yPercent: 110 -> 0` | `duration: 0.85`, `stagger: 0.045`, `ease: 'power4.out'` |
| `word-scroll-reveal` | Scrub (`top 80%` to `bottom 35%`) | Words transition sequentially from `opacity: 0.16` to `1` | `scrub: 0.5`, `stagger: 0.08`, `ease: 'none'` |
| `char-wave-stagger` | Enter (`top 86%`, `once: true`) | Characters animate `y: 26 -> 0`, `opacity: 0 -> 1` | `duration: 0.65`, `stagger: 0.018`, `ease: 'back.out(1.4)'` |
| `kinetic-scramble` | Enter (`top 88%`, `once: true`) or hover | Cycles random ASCII glyphs before resolving left-to-right | `duration: 1.1`, `ease: 'power2.out'` |
| `velocity-marquee` | Continuous + `ScrollTrigger.getVelocity()` | Seamless `-50%` horizontal loop whose `timeScale` scales/reverses with scroll speed | Base `duration: 20`, `ease: 'none'` |

### Scroll Stage & Canvas Defaults

| Module | Outer Track Height | Scrub / Lerp | DPR Cap | Off-Screen Behavior |
| :--- | :--- | :--- | :--- | :--- |
| **Spline Control** | `300vh–500vh` | `scrub: 1.1` | Runtime default | `IntersectionObserver` -> `splineApp.stop()` |
| **Motion Flow** | `350vh–450vh` | `scrub: 0.45` | `Math.min(dpr, 2)` | Draws only on scroll update / resize |
| **WebGL2 Fluid** | `100vh` or section fill | Pointer `lerp: 0.1` | `Math.min(dpr, 1.5)` | `IntersectionObserver` + `visibilitychange` pause |
| **Lenis Smooth Scroll** | Document root | `lerp: 0.09` | N/A | Disabled under `prefers-reduced-motion: reduce` |

## Checklist (run before reporting)

- [ ] Zero paid Club GSAP plugins (`SplitText`, `ScrollSmoother`) or third-party watermark scripts used
- [ ] All GSAP tweens and `ScrollTrigger` instances wrapped in `gsap.context()` and reverted on unmount
- [ ] All animations target only GPU-composited properties (`transform`, `opacity`, `clip-path`)
- [ ] `prefers-reduced-motion` handled via `gsap.matchMedia()`, rendering static legible states when active
- [ ] Custom cursors hidden on touch/coarse pointers and driven by `gsap.quickTo` without per-frame React state updates
- [ ] Canvas/WebGL DPR capped (`<= 2` for 2D, `<= 1.5` for WebGL shaders) and off-screen render loops paused
- [ ] Split-text elements preserve screen-reader accessibility via `aria-label` on the parent and `aria-hidden="true"` on split spans