# Home

Welcome to the **portfolio-6606** wiki — the maintenance and architecture reference for the personal portfolio of **Ganesh Bakkera** (AI/ML Engineer & Full Stack Developer).

This wiki documents everything an owner or contributor needs: from boot flow and design tokens to performance budgets, accessibility guarantees, the on-site AI assistant's brain, and deployment.

![Vue 3](https://img.shields.io/badge/Vue-3.5-42b883) ![Vite 8](https://img.shields.io/badge/Vite-8-646CFF) ![Three.js](https://img.shields.io/badge/Three.js-r185-000000) ![GSAP](https://img.shields.io/badge/GSAP-3-88CE02) ![Lenis](https://img.shields.io/badge/Lenis-1.3-78909C)

## What this site is

A **deploy-ready single-page app** built with **Vue 3 + Vite 8**, animated with **GSAP (ScrollTrigger + SplitText)**, rendered in 3D with **Three.js**, and smoothed with **Lenis**. It ships two coordinated themes — **Paper** (light) and **Nebula** (dark) — via a token-driven design system, plus a deterministic **on-site AI assistant** that answers recruiter questions from a Markdown knowledge base.

## Feature highlights

- **3D holographic hero** — Three.js galaxy field + wireframe core, choreographed by a GSAP intro and driven by mouse parallax; initializes after first paint so load stays snappy
- **Particle backdrop** — lazy Three.js particle cloud behind the projects banner, scroll-scrubbed via IntersectionObserver
- **GSAP reveal engine** — every section fades/slides/blurs in on scroll (`data-reveal` / `data-dir` / `data-delay` / `data-stack` / `data-parallax`)
- **Typed role rotator** + kinetic split-char hero title (chars reverted after intro to save memory)
- **Case-study project modal**, infinite marquee strip, floating dock, scroll-progress bar, magnetic buttons
- **On-site AI assistant** that answers questions, navigates sections, switches themes, and logs interactions
- **Low-RAM / mobile-first performance** — device-profile guards skip heavy work on weak devices (see [[Performance]])
- **WCAG-minded** — all interactive color pairs verified ≥ 4.5:1, visible focus rings, reduced-motion kill-switch (see [[Accessibility]])

## Quick start

```bash
npm install
npm run dev      # dev server → http://localhost:5173
npm run build    # production build → dist/
npm run preview  # preview the production build
npm run smoke    # build to dist-smoke/ + lightweight output audit
```

Full details in [[Getting Started]].

## Site map

| Area | Description |
| --- | --- |
| Hero | 3D scene, typed roles, CTA, scroll hint |
| About | Bio, focus areas, highlights |
| Experience | Research internship at BrightPitch |
| Education | B.Tech CSE (AIML), MGIT Hyderabad |
| Projects | 6 case studies with modal deep-dives |
| Expertise | 5 AI/ML domains with level + detail |
| Achievements | Flagship product, shipping, open source |
| Certifications | AWS, Oracle, NPTEL, Cisco + coding profiles |
| Skills | 31 skills across 5 categories |
| Contact | Email CTA, GitHub, LinkedIn + AI assistant |

## Where to change content

- **All content** lives in [`src/data/portfolio.js`](https://github.com/learnerforge/portfolio-6606/blob/main/src/data/portfolio.js) — see [[Content Management]]
- **Assistant's knowledge base** lives in `src/ai/notes.md` — plain Markdown, hot-reloads, see [[AI Assistant]]
- **Design tokens** live in `src/styles/main.css` — see [[Design System]]

## Recommended reading

- [[Architecture]] — file tree, boot flow, data flow
- [[Performance]] — memory per load, low-RAM strategy, `?mem=1` HUD
- [[Testing]] — the smoke test suite
- [[Deployment]] — Vercel / GitHub Pages / Netlify