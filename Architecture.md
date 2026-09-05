# Architecture

## Stack

| Layer | Tech |
| --- | --- |
| Framework | Vue 3.5 (Composition API, `<script setup>`) |
| Build | Vite 8 |
| Animation | GSAP 3.15 (ScrollTrigger, SplitText) |
| 3D | Three.js r185 (lazy) |
| Smooth scroll | Lenis 1.3 |

## File tree (src/)

```
src/
├── main.js                    # entry — mounts #app, fades #boot overlay
├── App.vue                    # shell: aurora, grain, progress, nav, sections, dock, back-top, AI FAB
├── ai/
│   ├── assistant.js           # deterministic intent engine (returns text/action/intent)
│   ├── notes.js               # parses notes.md → {title, aliases, body}; scores queries
│   └── notes.md               # assistant's editable knowledge base
├── components/
│   ├── NavBar.vue             # sticky nav: links, Hire Me CTA, theme toggle, burger + fullscreen menu
│   ├── HeroSection.vue        # 3D canvas, typed roles, split-char title, scroll out
│   ├── MarqueeStrip.vue       # infinite scrolling strip
│   ├── AboutSection.vue       # bio + focus + stats
│   ├── ExperienceSection.vue  # timeline
│   ├── EducationSection.vue   # education card
│   ├── ProjectsSection.vue    # banner particle backdrop + project list + modal
│   ├── ProjectModal.vue       # case-study deep dive (overlay z-200)
│   ├── ExpertiseSection.vue   # AI expertise grid
│   ├── AchievementsSection.vue
│   ├── CertificationsSection.vue      # certs + coding profiles (LeetCode/GFG/HR/CodeChef)
│   ├── SkillsSection.vue      # 5 skill categories
│   ├── ContactSection.vue     # email CTA, GitHub, LinkedIn
│   ├── Footer.vue
│   ├── FloatingDock.vue       # macOS-style dock (z-120)
│   ├── IconSet.vue            # single inline-SVG icon set (24×24, 1.6 stroke)
│   ├── AiAssistant.vue        # chat FAB + panel (z-130, lazy-loaded)
│   ├── cards/                 # 8 card components (SkillCell, ProjectCard, ...)
│   └── ui/SectionHeader.vue   # standard "index + title + sub" section header
├── composables/
│   ├── useTheme.js            # theme singleton (Paper/Nebula), localStorage sync
│   ├── useSmoothScroll.js     # Lenis + ScrollTrigger ticker + anchor delegation
│   ├── useReveal.js           # data-reveal / data-parallax scroll engine
│   └── useCursor.js           # custom dot+ring cursor (fine pointers only)
├── data/
│   └── portfolio.js           # single source of truth for ALL content
├── styles/
│   └── main.css               # full design system + themes
├── three/
│   ├── heroScene.js           # hero WebGL scene (galaxy, core, orbs)
│   └── particleBackdrop.js    # projects banner particle cloud
└── utils/
    ├── device.js              # cached device profile (reduced/coarse/fine/lowRam)
    └── perfHud.js             # ?mem=1 debug memory/FPS HUD
```

## Boot sequence

1. **`index.html`** inlines a tiny script that sets `<html data-theme>` from `localStorage['portfolio.theme']` or `prefers-color-scheme` **before CSS paints** — prevents flash-of-wrong-theme. Also holds the SVG favicon, SEO/OG meta, and the `#boot` overlay.
2. **`src/main.js`** mounts `App.vue` into `#app`; on `window.load` fades out `#boot`.
3. **`App.vue` onMounted** → registers scroll listener, dynamically imports GSAP + ScrollTrigger, then `useSmoothScroll()` and `useCursor()` (both opt-out per device), `initMagnetic()`, and creates the scroll-progress tween. Adds `.perf-lite` on low-RAM/coarse/reduced, and lazy-loads `perfHud` when `?mem=1`.
4. **Section components** register their own `useReveal()` triggers and (for Hero/Projects) their WebGL scenes after first paint.

## Data flow

- **Authoring content** = editing one file: [`portfolio.js`](https://github.com/learnerforge/portfolio-6606/blob/main/src/data/portfolio.js). Sections read `portfolio.*` props directly (no store needed).
- The **AI assistant** merges structured `portfolio.js` data with the free-form `notes.md` knowledge base via `notes.js` scoring. See [[AI Assistant]].
- **Theming** is global CSS variables on `:root` / `[data-theme="dark"]` — components consume tokens only, so a theme switch re-themes everything in one attribute change. See [[Design System]].

## Lazy-loading map

| Chunk | Loaded by | When |
| --- | --- | --- |
| three.js (+ heroScene) | HeroSection | 400 ms after mount, **skipped ≤ 4 GB RAM** |
| three.js (+ particleBackdrop) | ProjectsSection | when banner enters viewport (IO rootMargin 300px), **skipped ≤ 4 GB RAM** |
| AiAssistant | App.vue `defineAsyncComponent` | on first interaction request / idle |
| SplitText | HeroSection | intro only; chars reverted after complete |
| lenis | useSmoothScroll | desktop, fine pointer, ≥ 4 GB (else native scroll) |
| perfHud | App.vue | only when URL has `?mem=1` |

This keeps the **initial JS** to ~104 kB gzip (index + GSAP + ScrollTrigger + lenis). three.js (~132 kB gzip) only ever loads on capable desktop/mobile hardware.

## Key wiring details

- **Anchor navigation**: `useSmoothScroll` delegates all `a[href^="#"]` clicks → `scrollToTarget()` (Lenis with global offset −84 px; falls back to native `scrollIntoView`).
- **Scroll progress bar**: GSAP ScaleTrigger, scrub 0.4 → `scaleX`.
- **Back-to-top**: `showTop` from window scroll `> 560px` (rAF-throttled), button on left bottom.
- **Reveal cleanup**: `useReveal` builds a `gsap.context()` scoped to the root so `ctx.revert()` on unmount removes all triggers safely.
- **WebGL teardown**: both scenes `renderer.dispose()` + `WEBGL_lose_context` + disconnect observers (see [[Performance]]).