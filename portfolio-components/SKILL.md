---
name: portfolio-components
description: "Creative engineering system for building 10 high-craft interactive portfolio components: Dot Matrix Reveal, Liquid Distortion, Particle Morph, Record Wall, Rift Transition, Floral Scramble, Grid Collage, Book Flip, Warped Grid, and Walkthrough Zoom. Implements deterministic 60fps animations using GSAP (ScrollTrigger, Flip, Observer), Lenis, WebGL2/Three.js shaders, HTML5 Canvas, and CSS 3D transforms. Use whenever designing or coding interactive portfolios, creative agency showcases, WebGL galleries, page transitions, or kinetic typography—even if the user does not name the skill."
---

# Portfolio Components (Creative Engineering System)

This skill provides production architectures for **10 signature portfolio components** built on **GSAP (`ScrollTrigger`, `Flip`, `Observer`)**, **Lenis**, **HTML5 Canvas**, **WebGL2 / Three.js**, and **CSS 3D**.

- **Zero code bloat:** Implement clean, modular components tailored to the project's framework (`Next.js App Router`, `React/Vite`, or `Vanilla TS`) without external SaaS injectors or watermarked scripts.
- **Complete specifications:** Exact engines, shader uniforms, interaction physics, and accessibility fallbacks live in [Component Operations Reference](#component-operations-reference) and [Engine & Parameter Matrix](#engine--parameter-matrix).

## Workflow

1. **Audit stack and media assets first.**
   - Inspect `package.json` and install only required dependencies: `gsap` and `lenis` for DOM/Canvas/CSS 3D components, plus `three` (or `ogl`) only when WebGL2 shader components are requested.
   - Verify image/video aspect ratios, CORS headers (essential for WebGL texture uploads), and asset budgets before initializing canvases.
2. **Establish root scroll and GPU foundations.**
   - Synchronize `Lenis` (`lerp: 0.09`) with `gsap.ticker` and `ScrollTrigger.update` at the app root, setting `gsap.ticker.lagSmoothing(0)`.
   - Share a single WebGL context or virtual scroll loop across grid/distortion galleries rather than spawning separate WebGL contexts per card.
3. **Build and verify one focal component per section.**
   - Implement the hero component first, validate resize handling, pointer physics, and reduced-motion fallbacks, then proceed to subsequent sections.
   - Never mount multiple full-viewport WebGL scenes (`Particle Morph`, `Warped Grid`, `Walkthrough Zoom`) inside the same active viewport simultaneously.
4. **Run the self-check checklist before reporting.**
   - Confirm every guardrail in [Checklist](#checklist-run-before-reporting) passes, verify zero memory or context leaks on unmount, and summarize what was built.

## Mandatory Guardrails

- **GPU-only animation properties:** Animate exclusively `transform` (`translate3d`, `scale`, `rotate`, `rotateX/Y/Z`), `opacity`, and `clip-path`. Never animate `top`, `left`, `width`, `height`, or layout margins.
- **Strict lifecycle and WebGL cleanup:** Wrap all GSAP animations in `gsap.context(..., scopeRef)` and call `ctx.revert()` on unmount. Dispose WebGL geometries, materials, textures, and `ResizeObserver` / `IntersectionObserver` instances on teardown.
- **Reduced motion compliance:** Gate scroll-driven 3D, shaders, and rapid scrambles inside `gsap.matchMedia()` checking `(prefers-reduced-motion: no-preference)`. Render static, high-contrast, fully legible layouts when reduced motion is active.
- **Mobile & GPU protection:** Cap 2D Canvas DPR at `2` and WebGL DPR at `1.5`. Pause `requestAnimationFrame` loops via `IntersectionObserver` when off-screen or when `document.hidden` is true, and provide touch-friendly fallbacks for hover-only physics.

## Component Operations Reference

### 1. Dot Matrix Reveal

- **Rendering Engine:** HTML5 2D `<canvas>` or WebGL2 instanced circle grid (`InstancedBufferGeometry`) sampling a hidden source `<img>` or `<video>` luminance map.
- **Reveal Mechanics:** Maps pixel brightness or alpha onto a uniform dot lattice (`spacing: 8–14px`) and animates each dot's radius from `0` to full cell radius via radial distance waves, simplex noise thresholds, or pointer proximity repulsion driven by `ScrollTrigger` or `IntersectionObserver`.
- **Fallback:** Renders a crisp static `<img>` with a subtle opacity fade when `prefers-reduced-motion: reduce` is enabled.

### 2. Liquid Distortion

- **Rendering Engine:** WebGL2 / Three.js plane mesh using a custom fragment shader with `u_texture`, `u_velocity`, `u_mouse`, and `u_time` uniforms.
- **Distortion Mechanics:** Displaces UV coordinates using procedural curl/simplex noise scaled by damped pointer or scroll velocity (`lerp: 0.08`), paired with subtle RGB chromatic aberration channel splitting (`±0.008` UV offset) and elastic decay on pointer leave.
- **Fallback:** Falls back to a GPU-composited CSS `transform: scale(1.04)` transition on touch devices or if WebGL context creation fails.

### 3. Particle Morph

- **Rendering Engine:** WebGL2 / Three.js `Points` system with custom vertex/fragment `ShaderMaterial` interpolating between equal-length `Float32Array` position buffers (`aPositionStart`, `aPositionTarget`).
- **Morph Mechanics:** Samples coordinates from 3D mesh surfaces, SVG paths, or off-screen text canvases and transitions via `mix(start, target, u_progress)` plus sinusoidal curl-noise turbulence (`sin(u_progress * PI) * u_turbulence`) and pointer repulsion force fields.
- **Fallback:** Displays static crossfaded SVG or high-DPI renders when WebGL2 is unavailable or reduced motion is active.

### 4. Record Wall

- **Rendering Engine:** CSS 3D stage (`perspective: 1200px`, `transform-style: preserve-3d`) or Three.js instanced sleeve planes controlled by GSAP `Observer` / `Draggable`.
- **Interaction Mechanics:** Arranges project/album jackets in an interactive 3D rack or grid where hovering/focusing tilts the jacket (`rotateY`, `translateZ`) and slides the inner vinyl/project disc outward (`translateX: 35%`, `rotateZ: 45deg`), optionally triggering Web Audio API preview playback and dynamic ambient backdrop tinting.
- **Fallback:** Provides keyboard-accessible arrow navigation and click-to-open case study modals on coarse pointers.

### 5. Rift Transition

- **Rendering Engine:** Dual-layer CSS `clip-path: polygon(...)` split masks or a WebGL post-processing tear shader synchronized with GSAP timelines or the View Transitions API.
- **Transition Mechanics:** Slices the outgoing view along an angled or jagged fault line (`0%` to `100%` diagonal coordinates), translates opposing halves apart along the tear vector with edge glow/chromatic contrast, and scales the incoming view forward from depth (`scale: 0.94 -> 1`, `opacity: 0 -> 1`).
- **Fallback:** Executes a clean `250ms` opacity crossfade under `prefers-reduced-motion: reduce`.

### 6. Floral Scramble

- **Rendering Engine:** Accessible DOM character splitter (`aria-label` on parent, `aria-hidden="true"` on inner spans) paired with GSAP `ScrollTrigger` and inline botanical SVG glyph nodes.
- **Animation Mechanics:** Substitutes unrevealed characters with cycling botanical/petal SVG glyphs that bloom open (`scale: 0 -> 1`, `rotate: -45deg -> 0`) before resolving left-to-right into target typography on viewport entry or hover.
- **Fallback:** Renders static legible text immediately when reduced motion is active.

### 7. Grid Collage

- **Rendering Engine:** Asymmetric CSS Grid layout powered by GSAP `ScrollTrigger` multi-track parallax and GSAP `Flip` layout state transitions.
- **Interaction Mechanics:** Assigns staggered vertical parallax speeds (`data-speed`) to variable-aspect-ratio tiles during scroll; clicking any tile captures `Flip.getState()`, seamlessly morphs the tile into a full-screen lightbox or case-study header via `Flip.from()`, and reverses cleanly on close.
- **Fallback:** Collapses to a balanced 2-column responsive grid with standard accessible dialog expansion on mobile or reduced motion.

### 8. Book Flip

- **Rendering Engine:** CSS 3D spine-hinged page stack (`perspective: 1800px`, `transform-style: preserve-3d`, `backface-visibility: hidden`) or Three.js vertex-bent page meshes.
- **Flip Mechanics:** Hinges double-sided spreads along the center spine (`transform-origin: left center`), interpolating `rotateY(0deg -> -180deg)` via pointer drag or scroll progress with dynamic crease-shadow gradients and `z-index` swaps at the `90deg` midpoint.
- **Fallback:** Switches to horizontal slide pagination with Previous/Next buttons and keyboard arrow support on narrow screens.

### 9. Warped Grid

- **Rendering Engine:** Single shared WebGL2 / Three.js scene mapping DOM grid item bounding boxes (`getBoundingClientRect`) to subdivided plane meshes (`16x16` segments) driven by virtual 2D scroll/drag (`Lenis` or `Observer`).
- **Warp Mechanics:** Deforms vertex Z-depth and UV curvature in the vertex shader using radial barrel/pincushion waves proportional to scroll or drag velocity (`sin(uv * PI) * u_velocity`), seamlessly wrapping tiles at viewport boundaries for infinite canvas exploration.
- **Fallback:** Renders a standard flat CSS Grid with subtle hover elevation when WebGL is disabled or reduced motion is preferred.

### 10. Walkthrough Zoom

- **Rendering Engine:** CSS 3D Z-axis corridor (`perspective: 1000px`, `transform-style: preserve-3d`) or Three.js `PerspectiveCamera` dolly pinned via GSAP `ScrollTrigger` (`pin: true`, `scrub: 0.8`).
- **Depth Mechanics:** Positions project frames and typography slabs at staggered `Z` depths (`-600px` to `-6000px`) inside a sticky `100vh` viewport; scrolling advances camera Z-position forward, interpolating scale, opacity, and depth-fog blur as each layer passes through the focal plane.
- **Fallback:** Unpins into a vertical sequence of stacked editorial cards with gentle fade-in reveals under `prefers-reduced-motion: reduce`.

## Engine & Parameter Matrix

| Component | Primary Engine | Driver / Trigger | Key Uniforms / Properties | DPR Cap |
| :--- | :--- | :--- | :--- | :--- |
| **1. Dot Matrix Reveal** | 2D Canvas / Instanced WebGL | `ScrollTrigger` / Pointer | `dotRadius`, `gridSpacing`, `noiseThreshold` | `2.0` |
| **2. Liquid Distortion** | WebGL2 Fragment Shader | Pointer Velocity / `Lenis` | `u_velocity`, `u_strength`, `u_rgbShift` | `1.5` |
| **3. Particle Morph** | WebGL2 `Points` Shader | `ScrollTrigger` / State | `u_progress`, `u_turbulence`, `u_pointSize` | `1.5` |
| **4. Record Wall** | CSS 3D / Three.js | Hover / `GSAP Observer` | `rotateY`, `translateZ`, `sleeveSlideX` | `2.0` |
| **5. Rift Transition** | CSS `clip-path` / WebGL | Route / View Transition | `polygon` split vectors, `u_tearOffset` | `1.5` |
| **6. Floral Scramble** | DOM Splitter + GSAP | Viewport Enter / Hover | `glyphScale`, `rotate`, `resolveProgress` | N/A |
| **7. Grid Collage** | CSS Grid + `GSAP Flip` | Scroll Parallax + Click | `data-speed`, `Flip.getState()`, `absolute: true` | N/A |
| **8. Book Flip** | CSS 3D Spine / Three.js | Drag / `ScrollTrigger` | `rotateY(0..-180deg)`, `creaseShadowOpacity` | `2.0` |
| **9. Warped Grid** | Shared WebGL2 Plane Grid | Infinite Drag / `Lenis` | `u_velocity`, `u_bendStrength`, `u_uvOffset` | `1.5` |
| **10. Walkthrough Zoom** | CSS 3D Z-Stage / Three.js | Pinned `ScrollTrigger` | `translate3d(x, y, z)`, `depthFogOpacity` | `1.5` |

## Checklist (run before reporting)

- [ ] Zero code snippets or external SaaS watermark scripts injected into the project
- [ ] Single shared WebGL context used for multi-item galleries (`Warped Grid`, `Liquid Distortion`) with full geometry/texture disposal on unmount
- [ ] Every GSAP tween, `Flip`, and `ScrollTrigger` wrapped in `gsap.context()` and reverted on cleanup
- [ ] All animations mutate only GPU-composited properties (`transform`, `opacity`, `clip-path`) or shader uniforms
- [ ] `prefers-reduced-motion` handled via `gsap.matchMedia()`, rendering static accessible layouts when enabled
- [ ] Canvas/WebGL DPR capped (`<= 2.0` for 2D, `<= 1.5` for WebGL) and off-screen loops suspended via `IntersectionObserver`
- [ ] Interactive controls (`Record Wall`, `Grid Collage`, `Book Flip`) support full keyboard navigation and screen-reader labels