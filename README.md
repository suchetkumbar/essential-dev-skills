# Essential Dev Skills

**Production engineering, security, UX physics, and anti-slop standards that tutorials and AI coding agents routinely skip.**

AI coding tools ship working prototypes quickly, yet generated apps routinely fail on server-side security, atomic database state, perceptual UX ergonomics, 60fps motion choreography, and visual restraint. This repository packages five zero-bloat Agent Skills (`SKILL.md`) designed to turn fragile prototypes into production-grade software.

---

## Quick Install

Install all five skills globally across **Claude Code**, **Antigravity CLI**, **Gemini CLI**, **Cursor**, and **Windsurf** using the [Skills CLI](https://skills.sh):

```bash
npx skills add suchetkumbar/essential-dev-skills -g -y
```

Or install an individual skill:

```bash
npx skills add suchetkumbar/essential-dev-skills --skill app-security-hardening -g -y
npx skills add suchetkumbar/essential-dev-skills --skill cut-the-slop -g -y
npx skills add suchetkumbar/essential-dev-skills --skill perceptual-motion-ux -g -y
npx skills add suchetkumbar/essential-dev-skills --skill interactive-studio -g -y
npx skills add suchetkumbar/essential-dev-skills --skill portfolio-components -g -y
```

---

## Included Skills

| Skill | Focus Area | Concrete Rules & Capabilities |
| :--- | :--- | :--- |
| **`app-security-hardening`** | Confidentiality & Zero-Trust Backend Security | Closes **14 loopholes** in full-stack and AI-assisted apps: XSS in usernames, IDOR URL tampering, `/admin` access bypasses, exposed browser API keys, AI prompt injection, signup privilege escalation, client price tampering, unverified payment callbacks, coupon/credit race conditions, negative order quantities, OTP brute force, SQL/NoSQL injection & missing RLS, `.env` Git leaks, and malicious file uploads. |
| **`cut-the-slop`** | Anti-Slop Product, UI & Copy Refactoring | Enforces **20+ product and code standards** with Build/Audit modes and a `PASS/FAIL` delivery gate: distinctive product naming, named offers, single primary CTA, active-voice evidence-backed copy, removal of fake badges/vanity metrics/internal labels, 1 accent color, solid edit fills, purple-gradient removal, simplified type scales, merged navigation (`<= 5` links), flattened containers, Gestalt grouping, grid baseline alignment, decorative icon removal, seamless image blending, Higgsfield art-directed assets, progressive disclosure, and comment hygiene. |
| **`perceptual-motion-ux`** | Cognitive UX Laws & Physical Animation Physics | Unifies **19 principles** with quantitative thresholds: Fitts's Law (`>= 44×44px` targets), Hick's Law (`<= 5–7` choices), Doherty Threshold (`< 400ms` feedback), Von Restorff Effect, Frequency of Use, Peak-End Rule, Squash & Stretch, Anticipation, Origin Awareness, Follow Through, Slow In/Out easing, Arcs, Timing, Exaggeration, Secondary Action, Solid Drawing, Staggering, Rubber Banding, and Interruptible Motion. |
| **`interactive-studio`** | 60fps Web Motion & WebGL2 Shader Engineering | Replaces no-code motion suites with deterministic open-source code across three pillars: scroll-driven 3D Spline choreography, Apple-style scroll-scrubbed WebP canvas/all-intra video sequences, and tactile UI polish (Lenis smooth scroll, `quickTo` cursors, grain/grid overlays, zero-dependency split-text reveals, and interactive WebGL2 fluid shaders). |
| **`portfolio-components`** | High-Craft Interactive Showcase Components | Implements **10 signature components** with strict GPU and `prefers-reduced-motion` guardrails: Dot Matrix Reveal, Liquid Distortion, Particle Morph, Record Wall, Rift Transition, Floral Scramble, Grid Collage, Book Flip, Warped Grid, and Walkthrough Zoom. |

---

## Repository Structure

```text
essential-dev-skills/
├── README.md
└── skills/
    ├── app-security-hardening/
    │   └── SKILL.md
    ├── cut-the-slop/
    │   └── SKILL.md
    ├── interactive-studio/
    │   └── SKILL.md
    ├── perceptual-motion-ux/
    │   └── SKILL.md
    └── portfolio-components/
        └── SKILL.md
```

---

## Design Philosophy

* **Lean Context Footprint:** Every `SKILL.md` relies on structured rules, quantitative parameter matrices, and `PASS/FAIL` checklists without bloated code snippets so your coding agent stays fast and accurate.
* **Fail-Closed & Accessible by Default:** Security rules enforce server-side authority and atomic transactions; UI and motion rules enforce `prefers-reduced-motion`, ARIA semantics, and GPU-composited properties (`transform`, `opacity`, `clip-path`).
* **Zero Vendor Lock-In:** Built entirely on open web standards and standard libraries—no paid plugin subscriptions, watermarked scripts, or SaaS injectors.