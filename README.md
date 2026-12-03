# Essential Dev Skills

**The critical engineering skills tutorials and AI coding agents routinely skip.**

Modern AI tools make it fast to ship a working prototype, yet most generated apps fail on the exact details that separate a fragile demo from production software: server-side security, atomic transactions, accessible motion, and tactile UI craft. This repository packages battle-tested engineering standards into lightweight, context-efficient `SKILL.md` modules for developers and newcomers entering tech.

---

## Quick Install

Install all skills globally across **Claude Code**, **Antigravity CLI**, **Gemini CLI**, **Cursor**, and **Windsurf** using the [Skills CLI](https://skills.sh):

```bash
npx skills add suchetkumbar/essential-dev-skills -g -y
```

Or install an individual skill:

```bash
npx skills add suchetkumbar/essential-dev-skills --skill app-security-hardening -g -y
```

---

## Included Skills

| Skill | Focus Area | What It Enforces |
| :--- | :--- | :--- |
| **`app-security-hardening`** | Confidentiality & Zero-Trust Backend Security | Closes 14 common loopholes in AI-assisted and full-stack apps: XSS in usernames, IDOR URL tampering, `/admin` bypasses, exposed browser keys, prompt injection, signup privilege escalation, price tampering, fake payment callbacks, coupon race conditions, negative quantities, OTP brute force, SQL/NoSQL injection & RLS, `.env` Git leaks, and malicious file uploads. |
| **`interactive-studio`** | 60fps Web Motion & Shader Engineering | Replaces no-code motion suites with deterministic code across three pillars: scroll-driven 3D Spline choreography, Apple-style scroll-scrubbed canvas/video sequences, and tactile UI polish (Lenis smooth scroll, `quickTo` cursors, grain/grid overlays, zero-dependency split-text reveals, and WebGL2 fluid shaders). |
| **`portfolio-components`** | High-Craft Interactive UI Components | Implements 10 signature showcase components with strict GPU and reduced-motion guardrails: Dot Matrix Reveal, Liquid Distortion, Particle Morph, Record Wall, Rift Transition, Floral Scramble, Grid Collage, Book Flip, Warped Grid, and Walkthrough Zoom. |

---

## Repository Structure

```text
essential-dev-skills/
├── README.md
└── skills/
    ├── app-security-hardening/
    │   └── SKILL.md
    ├── interactive-studio/
    │   └── SKILL.md
    └── portfolio-components/
        └── SKILL.md
```

---

## How It Works

* **Automatic Triggering:** Once linked globally, your coding agent automatically loads the matching skill whenever you build authentication, checkout flows, file uploads, landing pages, or interactive UI components.
* **Lean Context Footprint:** Every `SKILL.md` uses structured rules, parameter matrices, and checklists without bloated boilerplate so your agent stays fast and focused.
* **Built-In Guardrails:** Every skill enforces framework cleanup, accessibility (`prefers-reduced-motion`, ARIA labels), and fail-closed server validation by default.