# Getting Started

## Prerequisites

- **Node.js ≥ 20.19** (Vite 8 requirement) — CI uses Node 22
- npm (installed with Node)

## Install

```bash
npm install
```

## Development

```bash
npm run dev
```

Starts Vite at `http://localhost:5173`. Hot-reloads on save.

## Production build

```bash
npm run build
```

Outputs to `dist/`. The `base` is set to `./`, so `dist/` works on **any** static host — Vercel, Netlify, GitHub Pages, or a plain CDN.

## Preview the build

```bash
npm run preview
```

Serves the production build locally so you can verify the real bundle (not the dev server).

## Smoke test

```bash
npm run smoke
```

Builds to `dist-smoke/` and runs `node smoke.mjs` — a lightweight output audit that fails the build if a critical assumption breaks (boot overlay, mount point, font stack, title). See [[Testing]].

## Scores & gates

No test framework is installed by choice — this repo uses Git hooks / the smoke script rather than pulling in a suite. The CI workflow runs `npm run build` (not `smoke`) on push; run `npm run smoke` locally before committing.

## Useful env

- `?mem=1` on the URL loads the in-page **memory HUD** (JS heap, device RAM, DOM nodes, canvases, FPS). See [[Performance]].

## Common tasks

- **Change content** → [`src/data/portfolio.js`](https://github.com/learnerforge/portfolio-6606/blob/main/src/data/portfolio.js) (see [[Content Management]])
- **Teach the assistant** → edit [`src/ai/notes.md`](https://github.com/learnerforge/portfolio-6606/blob/main/src/ai/notes.md) (see [[AI Assistant]])
- **Change colors/themes** → `src/styles/main.css` tokens (see [[Design System]])
- **Add an icon** → [`src/components/IconSet.vue`](https://github.com/learnerforge/portfolio-6606/blob/main/src/components/IconSet.vue)

## Troubleshooting

- **Port already in use** → Vite picks another port or run with `--port 5174`.
- **WebGL black screen** → the 3D scenes never initialize on `deviceMemory ≤ 4` GB. Desktop with an old GPU: check `three` doesn't throw in console.
- **`npm run smoke` fails** → run `npm run build` and read the failing check in `smoke.mjs`; it's usually a changed title, font stack, or removed element id.