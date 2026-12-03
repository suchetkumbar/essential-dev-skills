---
name: perceptual-motion-ux
description: "Unified UX psychology and physical motion engineering system governing interface ergonomics, cognitive load, and tactile animation physics. Models 19 core principles: Fitts's Law, Hick's Law, Doherty Threshold, Von Restorff Effect, Frequency of Use, Peak-End Rule, Squash and Stretch, Anticipation, Origin Awareness, Follow Through, Slow In and Slow Out, Arcs, Timing, Exaggeration, Secondary Action, Solid Drawing, Staggering, Rubber Banding, and Interruptible Motion. Use whenever designing or building interactive UI components, micro-interactions, navigation flows, transitions, modals, drawers, or tactile web/mobile interfaces—even if the user does not name the skill."
---

# Perceptual Motion & UX Engineering

This skill unifies **cognitive UX laws** with **physical animation principles** so interfaces feel instantaneous, spatially coherent, and ergonomically effortless.

- **Zero code bloat:** Apply principles directly using the project's existing styling and motion stack (CSS transforms, WAAPI, GSAP, or Motion) without injecting bloated boilerplate or external scripts.
- **Complete 19-principle specification:** Exact behavioral rules and quantitative thresholds live in [Cognitive & Ergonomic UX Laws](#cognitive--ergonomic-ux-laws), [Physical & Kinetic Animation Principles](#physical--kinetic-animation-principles), and [Quantitative Reference Matrix](#quantitative-reference-matrix).

## Workflow

1. **Audit layout ergonomics and cognitive load first.**
   - Size and position interactive targets using **Fitts's Law** and **Frequency of Use**.
   - Reduce decision friction with **Hick's Law** and establish visual hierarchy via the **Von Restorff Effect**.
2. **Enforce perceptual speed budgets.**
   - Guarantee system feedback under the **Doherty Threshold** (`<= 400ms`) using optimistic UI updates, tactile press states, or skeleton placeholders.
3. **Choreograph spatial transitions and physics.**
   - Anchor every scale/rotation transform with **Origin Awareness**, guide trajectories along natural **Arcs** with **Slow In and Slow Out** easing, and sequence grouped items via **Staggering**.
   - Use spring physics so every gesture supports **Interruptible Motion**, **Follow Through**, and boundary **Rubber Banding**.
4. **Polish emotional inflection points.**
   - Apply **Anticipation**, **Exaggeration**, and **Secondary Action** sparingly to high-value actions, and craft memorable completion moments for the **Peak-End Rule**.
5. **Run the self-check checklist before reporting.**
   - Validate all items in [Checklist](#checklist-run-before-reporting), verify reduced-motion fallbacks, and summarize what was applied.

## Mandatory Guardrails

- **GPU-only animation properties:** Animate exclusively `transform` (`translate3d`, `scale`, `rotate`), `opacity`, and `clip-path`. Never animate layout-triggering properties (`top`, `left`, `width`, `height`, `margin`).
- **Interruptibility by default:** Never lock user input during transitions; use velocity-preserving springs or retargetable animations so mid-flight reversals feel seamless.
- **Reduced motion compliance:** Respect `prefers-reduced-motion: reduce` by replacing spatial translations, squash/stretch, and exaggeration with fast (`<= 150ms`) opacity crossfades while preserving all UX ergonomics.

---

## Cognitive & Ergonomic UX Laws

### 1. Doherty Threshold
- **Principle:** System productivity and user flow peak when interaction feedback occurs in **under 400ms**.
- **Application:** Acknowledge every click, tap, or submission within `100ms` via active press states (`scale: 0.97`), trigger optimistic UI updates immediately, and display layout-matched skeletons or progress indicators whenever network latency exceeds `400ms`.

### 2. Fitts's Law
- **Principle:** Time to acquire a target is a function of distance to the target and the target's size.
- **Application:** Enforce minimum `44×44px` touch targets (`36×36px` minimum on desktop pointers) with `>= 8px` separation between adjacent controls, expand clickable hit areas via padding, and place primary actions near natural cursor/thumb zones.

### 3. Hick's Law
- **Principle:** Decision time increases logarithmically with the number and complexity of choices.
- **Application:** Cap top-level navigation and toolbar actions at `5–7` items, progressively disclose advanced settings inside drawers or accordions, and highlight one recommended default option.

### 4. Von Restorff Effect (Isolation Effect)
- **Principle:** An item that visually differs from a homogeneous group is significantly more likely to be noticed and remembered.
- **Application:** Reserve high-contrast accent fills, distinct elevation, or subtle motion cues exclusively for the single primary CTA or critical alert on screen—never dilute isolation across competing buttons.

### 5. Frequency of Use
- **Principle:** Interface layout and interaction weight must prioritize actions proportional to how often users perform them.
- **Application:** Surface high-frequency actions directly in primary viewports with zero-click or single-click access and fast transitions (`120–180ms`), while tucking rare or destructive actions behind secondary menus with confirmation friction.

### 6. Peak-End Rule
- **Principle:** Users judge an entire experience largely based on its most intense emotional peak and its final concluding moment.
- **Application:** Pair key milestones (checkout completion, onboarding finish, task streak) with crisp celebratory micro-animations (`250–450ms` spring settle + subtle confetti/checkmark draw), and design calm, reassuring empty and error recovery states.

---

## Physical & Kinetic Animation Principles

### 7. Origin Awareness
- **Principle:** Elements must enter, expand, and collapse from the exact spatial point that triggered them to preserve mental models.
- **Application:** Set `transform-origin` dynamically to the trigger button, cursor coordinate, or card anchor (`top right` for profile dropdowns, card center for lightbox expansions) rather than defaulting to viewport center.

### 8. Timing
- **Principle:** Animation duration communicates physical mass, spatial distance, and urgency.
- **Application:** Keep micro-interactions (`toggles`, `hovers`, `ripples`) snappy at `100–200ms`, standard component transitions (`menus`, `toasts`, `tabs`) at `200–350ms`, and full-screen layout or modal transitions at `350–500ms`.

### 9. Slow In and Slow Out
- **Principle:** Real-world objects accelerate and decelerate gradually due to inertia rather than moving at constant linear velocity.
- **Application:** Ban `linear` easing on UI movement; use asymmetric deceleration (`cubic-bezier(0.22, 1, 0.36, 1)`) for elements entering view, acceleration (`cubic-bezier(0.4, 0, 1, 1)`) for elements exiting view, and symmetric ease-in-out (`cubic-bezier(0.4, 0, 0.2, 1)`) for on-screen state morphs.

### 10. Interruptible Motion
- **Principle:** Interfaces must respond immediately to new user input even while an animation is mid-execution.
- **Application:** Drive gestures, drawers, and hover states with critically damped or slightly underdamped springs that inherit current velocity on reversal instead of queuing animations or blocking pointer events.

### 11. Staggering
- **Principle:** Choreographing grouped items with slight sequential offsets guides eye tracking and prevents visual clutter.
- **Application:** Offset sibling list items, cards, or text lines by `30–60ms` per item, capping total stagger cascade duration at `<= 400ms` so large lists never feel sluggish.

### 12. Rubber Banding
- **Principle:** Elastic resistance at scroll or drag boundaries signals physical limits without abrupt, jarring stops.
- **Application:** Apply damped logarithmic resistance (`offset * 0.25–0.35`) when overscrolling pull-to-refresh headers, carousel edges, or bottom sheets past their bounds, snapping back smoothly on release.

### 13. Anticipation
- **Principle:** A brief preparatory counter-movement signals upcoming action and builds kinetic energy.
- **Application:** Preceding major launches, deletions, or card ejections with a subtle `40–80ms` pullback (`scale: 0.96` or `-4px` counter-shift) before executing the primary forward motion.

### 14. Follow Through
- **Principle:** Connected parts of an object continue moving slightly after the primary body stops, settling naturally according to mass.
- **Application:** Allow inner icons, labels, or badge counters inside moving cards and drawers to lag by `20–40ms` and settle with a subtle spring overshoot (`1–3%`) after the outer container lands.

### 15. Squash and Stretch
- **Principle:** Subtle volume-preserving deformation conveys elasticity, tactile weight, and responsiveness during impact or rapid motion.
- **Application:** Apply restrained inverse axis scaling (`scaleX: 1.04, scaleY: 0.96` on press; `scaleX: 0.97, scaleY: 1.03` on release) to tactile buttons, switches, and bouncy badges while keeping text crisp.

### 16. Exaggeration
- **Principle:** Pushing motion curves or scale slightly beyond strict realism clarifies state changes and injects personality.
- **Application:** Use heightened spring bounce or scale pops (`scale: 1.12 -> 1.0`) exclusively on low-frequency celebratory moments (likes, achievements, onboarding wins), avoiding exaggeration on repetitive utility controls.

### 17. Arcs
- **Principle:** Organic trajectories follow curved paths rather than mechanical straight lines.
- **Application:** Animate floating badges, drag-to-cart items, or expanding FABs along parabolic or curved `translateX` + `translateY` easing curves (using mismatched X/Y timing curves) instead of rigid diagonal lines.

### 18. Secondary Action
- **Principle:** Supporting micro-animations reinforce the primary action without competing for visual focus.
- **Application:** Pair a primary button click or toggle switch with a subtle ambient ring pulse, icon morph, or neighbor shift that completes within the same `150–250ms` window as the main transition.

### 19. Solid Drawing
- **Principle:** UI elements must maintain consistent perspective, depth hierarchy, lighting, and volume across 2D and 3D transforms.
- **Application:** Align border highlights, directional drop shadows, backdrop blur elevation tiers, and `perspective` values consistently so tilted cards, stacked sheets, and Z-axis modals share a unified physical space.

---

## Quantitative Reference Matrix

| # | Principle | Category | Target Parameter / Threshold | Implementation Rule |
| :--- | :--- | :--- | :--- | :--- |
| **1** | **Exaggeration** | Animation | `1.08–1.15x` peak overshoot | Reserve for milestones; suppress on high-frequency tools |
| **2** | **Origin Awareness** | Animation | Dynamic `transform-origin` | Anchor expansion/collapse directly to trigger coordinates |
| **3** | **Staggering** | Animation | `30–60ms` step (`<= 400ms` total) | Cascade sibling entrances; cap total group delay |
| **4** | **Squash & Stretch** | Animation | `±3% to 5%` inverse axis scale | Preserve volume (`scaleX * scaleY ≈ 1`) on tactile presses |
| **5** | **Rubber Banding** | Animation | `0.25–0.35` boundary damping | Apply logarithmic resistance past scroll/drag limits |
| **6** | **Doherty Threshold** | UX Law | `< 400ms` response budget | Instant press feedback (`< 100ms`) + optimistic UI/skeletons |
| **7** | **Anticipation** | Animation | `40–80ms` counter-motion | Subtle pullback (`scale: 0.96`) prior to major transitions |
| **8** | **Fitts's Law** | UX Law | `>= 44×44px` target, `>= 8px` gap | Enlarge primary targets and place near thumb/cursor reach |
| **9** | **Slow In & Slow Out** | Animation | Asymmetric `cubic-bezier` | Fast-out/slow-in for entrances; slow-out/fast-in for exits |
| **10** | **Hick's Law** | UX Law | `<= 5–7` visible choices | Group complex options via progressive disclosure |
| **11** | **Follow Through** | Animation | `20–40ms` child inertia lag | Inner elements settle slightly after parent container stops |
| **12** | **Arcs** | Animation | Curved X/Y easing trajectories | Offset horizontal and vertical easing for natural paths |
| **13** | **Von Restorff Effect** | UX Law | `1` isolated focal element | Contrast primary CTA exclusively via color, scale, or motion |
| **14** | **Timing** | Animation | `100–200ms` micro / `200–450ms` layout | Scale duration strictly to element mass and travel distance |
| **15** | **Interruptible Motion** | Animation | Velocity-preserving springs | Never block input or queue animations during mid-flight |
| **16** | **Secondary Action** | Animation | `150–250ms` supporting cue | Subtle icon/ring/neighbor reaction reinforcing main action |
| **17** | **Solid Drawing** | Animation | Unified Z-elevation & lighting | Keep shadows, borders, and `perspective` spatially consistent |
| **18** | **Frequency of Use** | UX Law | `0–1` clicks for core tasks | Expose daily actions upfront; tuck rare actions in menus |
| **19** | **Peak-End Rule** | UX Law | Polished completion & recovery | Craft memorable success feedback and calm error/empty states |

## Checklist (run before reporting)

- [ ] Interactive targets meet `>= 44×44px` touch size (**Fitts's Law**), choices are scoped to `<= 5–7` (**Hick's Law**), and high-frequency actions require minimal clicks (**Frequency of Use**)
- [ ] Primary CTA is visually isolated (**Von Restorff Effect**) and all interactions acknowledge input under `400ms` (**Doherty Threshold**)
- [ ] Every modal, menu, and popover expands from its trigger's coordinates (**Origin Awareness**) with asymmetric easing (**Slow In and Slow Out**) and appropriate duration (**Timing**)
- [ ] Animations are velocity-retargetable mid-flight (**Interruptible Motion**), support boundary elasticity (**Rubber Banding**), and respect `prefers-reduced-motion`
- [ ] Grouped entrances use `30–60ms` offsets (**Staggering**), child elements settle naturally (**Follow Through**), and depth/shadows remain consistent (**Solid Drawing**)
- [ ] High-value milestones deliver rewarding completion states (**Peak-End Rule**) with restrained **Anticipation**, **Squash & Stretch**, **Exaggeration**, **Arcs**, and **Secondary Action**