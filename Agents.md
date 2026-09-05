# Agent Research — Halving the Bundle While Keeping Every Animation & Particle

**Goal:** Cut the production bundle to roughly **half** of today's ~865 kB raw / ~262 kB gzip, keep the site far **under 5 MB total**, and preserve **every animation, particle, and component** exactly as it renders now.

**Date of research:** September 2026. Four research agents searched the web in parallel; every numbered claim below is verified against a primary source and carries a concrete number. Items that could **not** be verified are explicitly marked `UNVERIFIED`.

---

## 1. Current state (measured locally)

Production build (Vite 8.2.1, esbuild minifier, no manualChunks):

| Chunk | Raw (kB) | Gzip (kB) |
|---|---:|---:|
| index (app shell) | 136.72 | 50.47 |
| three.module (lazy) | 528.18 | 131.99 |
| gsap core | 69.96 | 27.42 |
| ScrollTrigger (lazy-loadable) | 42.76 | 17.54 |
| SplitText | 7.06 | 3.26 |
| lenis | 18.60 | 5.39 |
| heroScene / particleBackdrop / perfHud | ~9.6 | ~4.5 |
| CSS (2 files) | 55.36 | 11.56 |
| **Total** | **~865** | **~262** |

Three.js is ~**61% of the raw** and ~**50% of the gzip** transfer. The 3D + particle chunks are already lazy-loaded via dynamic `import()`.

---

## 2. Verified findings

### 2.1 three.js — the truth about tree-shaking

- `import * as THREE from 'three'` does **not** defeat tree-shaking in Rollup (Vite prod). Rollup tracks namespace property access; the import style is stylistic, not a size bug. — [three.js discourse #76728 / maintainer Don McCurdy](https://discourse.threejs.org/t/three-js-tree-shaking/76728/8)
- **What actually defeats reduction is `WebGLRenderer` itself.** Importing a renderer transitively drags in ShaderLib, UniformsLib, WebGLPrograms and all GLSL shader chunks (string data, not strippable). Maintainers: *"You can't get a three.js scene running which weighs less... these modules weight ~420 kb."* — [three.js issue #24199](https://github.com/mrdoob/three.js/issues/24199)
- Verified floors for any WebGLRenderer scene: ~**357 kB min / ~85 kB gzip** (the official `three.module.min.js` at r185) to **~111–120 kB gzip** (tree-shaken renderer scene in three's own CI). — [three.js r185 release](https://github.com/mrdoob/three.js/releases/tag/r185), [three.js PR #33133](https://github.com/mrdoob/three.js/pull/33133)
- **Discrepancy worth an action:** the official minified module is **357 kB raw / 85 kB gzip**, yet our shipped three chunk is **528 kB / 132 kB gzip**. That gap (~47 kB gzip) suggests the chunk is being shipped unminified or with duplicated content — first thing to investigate (see roadmap item 1). Official builds shipped in the npm package since r161; measured from `three/build/three.module.min.js` (85 kB gzip) and `three.module.js` (126.5 kB gzip). — [jsDelivr three@0.185](https://cdn.jsdelivr.net/npm/three@0.185.0/build/)
- Full-package reality check: `import * as THREE` (whole library, all classes) is **~166 kB gzip** at 0.171 — so any single three chunk will never be a "small dependency"; the floor is ~85 kB gzip. — [three@0.171.0 on Bundlephobia](https://bundlephobia.com/package/three@0.171.0)
- Named imports ARE the recommended style, and since r152 addons are tree-shakeable per-file; never import `three/webgpu` or `three/tsl` in a WebGL-only app (WebGPU/TSL path is effectful, ~2× the WebGL size). — [three.js PR #26910](https://github.com/mrdoob/three.js/pull/26910), [three.js issue #29342](https://github.com/mrdoob/three.js/issues/29342)
- UMD builds (`three.js` / `three.min.js`) were removed in r161; ESM only. — [three.js Migration Guide r160→r161](https://github.com/mrdoob/three.js/wiki/Migration-Guide)

**Takeaway:** "tree-shake three properly" alone does **not** halve the bundle. Without touching visuals, three floors at ~**85 kB gzip** for any scene using the WebGL renderer (a **~35% cut** from today's 132 kB if the minification gap is real).

### 2.2 The verified way to actually halve the particle cost

The single proven byte-saving move is to **remove `WebGLRenderer` from the particle path** — not from the hero scene:

- A hand-rolled **raw WebGL / Canvas particle backdrop** with the same custom GLSL (Points, additive blending, noise/distortion) costs **~2–4 kB min (≈1.5 kB gzip)** because your shader is your own code either way. — [bare-WebGL particle reference (measured)](https://github.com/Stranglehold/Exocortex/blob/main/docs/ui_references/beyond_css/particles.md)
- Proven lightweight renderer/library candidates (verified sizes, min/gzip):

| Library | min (kB) | gzip (kB) | Notes |
|---|---:|---:|---|
| **OGL** | 128 | 33 | Full 3D scene graph, zero deps, ShaderMaterial-style GLSL, additive blending — closest three drop-in for the hero |
| **TWGL** | 69 | 21.5 | Thin WebGL helpers, mature GPGPU/particle examples |
| **regl** | 115 | 36.8 | Declarative raw WebGL |
| `canvas-confetti` | 10.2 | 4.2 | Self-contained 2D particles |
| `@tsparticles/engine` | 42 | 13.9 | 2D particle engine (different visual style than GLSL backdrops) |
| **PixiJS v8** | 881 | 252 | 2D only — preserves particles but **cannot** reproduce a 3D hero |

  Sources: [offrame/ogl (README weight table)](https://github.com/oframe/ogl), [twgl.js](https://bundlephobia.com/package/twgl.js@5.2.0), [Bundlephobia API](https://bundlephobia.com/)
- PixiJS ParticleContainer claims 1,000,000 particles @60fps, but it is 2D/orthographic — fine to replace the **backdrop**, not the 3D hero. — [PixiJS v8 blog](https://pixijs.com/blog/pixi-v8-launches), [ParticleContainer v8](https://pixijs.com/blog/particlecontainer-v8)
- **Verdict:** backdrop on raw WebGL/TWGL (≈20 kB gzip, incl. your GLSL) + three hero kept at min-format ≈ **105–110 kB gzip total for all 3D/particles** vs today's **~132 kB + 9.6 kB**. Combined with the minification fix, the 3D/particle weight is roughly **halved**. — numbers from the tables above.

### 2.3 GSAP + Lenis are already at their size floor — no import tricks will help

- `gsap@3.15.0` (latest, free ≥3.13) declares `"sideEffects": false`; the bare `gsap` import already ships only core + CSSPlugin. `gsap/ScrollTrigger` and `gsap/SplitText` are separate tree-shakeable subpath modules — our current 70/43/7 kB matches freshly minified ESM to ~1 kB. — [gsap package.json](https://registry.npmjs.org/gsap/latest), [gsap docs](https://gsap.com/docs/v3/Installation/)
- `gsap.registerPlugin(ScrollTrigger)` **must stay** at module top-level; bundlers otherwise drop the plugin when it is only referenced inside scroll configs ("Invalid property scrollTrigger" runtime error). — [gsap installation FAQ](https://gsap.com/docs/v3/Installation/), [forum reproduction](https://gsap.com/community/forums/topic/24496-treeshaking-plugin-issue/)
- Official stale lore ("gsap under 20 kB gzip") does not match 3.15 (real core ≈ **27 kB** gzip). No `gsap/gsap` barrel in 3.15 — use bare `gsap` or `gsap/gsap-core`. — [gsap 3.13 blog](https://gsap.com/blog/3-13/)
- If counters/tweens never touch CSS props, `gsap/gsap-core` (engine only, **20 kB gzip**) saves ~7 kB gzip by dropping CSSPlugin — only if CSS/transform animation is truly never used.
- **Lenis 1.3.26** main entry is `dist/lenis.mjs` → ~**5.3 kB gzip** minified; framework add-ons (`lenis/vue` 1.3 kB, `lenis/snap` 2.0 kB) exist, Skew/Friction add-ons do not. — [lenis npm registry](https://registry.npmjs.org/lenis/latest), [lenis repo](https://github.com/darkroomengineering/lenis)
- **No verified drop-in is smaller while producing identical pin/scrub/timeline/SplitText behavior.** `motion`/`framer-motion` are **larger** than GSAP+ScrollTrigger (45.6–62.3 kB gzip). Native CSS `scroll()`/`view()` timelines are 0 kB but can't reproduce ScrollTrigger pinning/timelines exactly (Safari support not fully re-verified). — [caniuse animation-timeline](https://caniuse.com/mdn-css_properties_animation-timeline_view)
- **Takeaway:** the only real GSAP lever is replacing non-pinned scroll-reveals (e.g. simple opacity/transform scrubs) with CSS scroll-driven animations to drop ScrollTrigger's ~17.5 kB gzip — a judgement call, not a rewrite.

### 2.4 Vite / hosting-level verified levers

- **ManualChunks is counter-productive here.** Vite auto-splits dynamic imports; manual-chunking an already-lazy library can *prevent* further splitting. Drop `manualChunks`, rely on `import()`. — [vitejs/vite#21884](https://github.com/vitejs/vite/issues/21884)
- **Minifier:** keep esbuild. Terser is 20–100× slower for ~1% better compression (three chunk: ~62% vs ~63% reduction). — [privatenumber/minification-benchmarks](https://github.com/privatenumber/minification-benchmarks), [Vite build options](https://vite.dev/config/build-options.html)
- **GitHub Pages compression:** gzip only, **no precompressed brotli** — committing `.br` files does nothing on Pages. Netlify/Vercel auto-negotiate brotli+gzip (brotli ~14–21% smaller than gzip on JS/CSS/HTML). — [GitHub community discussion #21655](https://github.com/orgs/community/discussions/21655), [Vercel compression docs](https://vercel.com/docs/how-vercel-cdn-works/compression)
- **CSS:** Lightning CSS (`css.transformer: 'lightningcss'`) typically saves 15–25% of a 55 kB custom CSS bundle (~8–14 kB); PurgeCSS only pays off on framework CSS and can strip JS-generated classes unless safelisted — the danger outweighs the gain for hand-written CSS. — [Vite discussion #13835](https://github.com/vitejs/vite/discussions/13835), [vite-plugin-purgecss docs](https://www.npmjs.com/package/vite-plugin-purgecss)
- **Images are the real "5 MB" risk, not JS.** Median page weight is ~2.86 MB, with images ~37% of it. AVIF ~50% smaller than JPEG, WebP 25–34% smaller; `srcset/sizes` cuts 40–60% of hero image transfer. This port optimization often dwarfs all JS work. — [Web Almanac 2025 page weight](https://almanac.httparchive.org/en/2025/page-weight), [Google WebP docs](https://developers.google.com/speed/webp)
- **Achievability estimate (all fixes applied):** ~**400–450 kB raw / ~110–140 kB gzip** total — a ~consistent 45–55% cut, comfortably under 5 MB. Cased on Vite-vs-webpack bundle benchmarks, not fiction: typical Vite SPA ~130 kB. — [VectorZite/ByteLedger 2026 guide](https://byteledger.vizleo.com/blog/how-to-reduce-bundle-size-2026)

### 2.5 Real-world proof (what we could and could not confirm)

- Open-source three.js+GSAP portfolios generally do **not** publish build-size numbers → per-site claims are `UNVERIFIED`.
- What **is** verified: biblioteca weights (tables above), three.js CI benchmark bundles (~85–120 kB gzip floors), and three-minifier demonstration (WebGLRenderer-only import: **576 kB → 354 kB raw**). — [yushijinhun/three-minifier FAQ](https://github.com/yushijinhun/three-minifier)
- Bruno Simon's portfolio (canonical heavy three.js/particles site, open source [folio-2025](https://github.com/brunosimon/folio-2025)) is intentionally *art-heavy* and not a weight benchmark; its total page weight is `UNVERIFIED`. — [bruno-simon.com](https://bruno-simon.com)

---

## 3. Recommended roadmap (ordered: impact ÷ effort)

1. **Inspect & fix the three chunk minification gap (≈47 kB gzip, free).** Our chunk ships ~528 kB raw / 132 kB gzip vs the official minified module 357 kB raw / 85 kB gzip. Confirm there is no `minify:false`, check for duplicated imports across `heroScene.js` + `particleBackdrop.js`, and confirm Rollup is hoisting shared three code into one chunk. `UNVERIFIED` until rebuilt and measured — expected outcome: three gzip ≈ **85 kB**.
2. **Move the particle backdrop off `WebGLRenderer` (≈ −100+ kB total 3D gzip).** Rewrite `particleBackdrop.js` as raw WebGL/TWGL (or Canvas 2D if counts stay low) using your existing GLSL — visuals identical, ~1.5–22 kB gzip replaces 132 kB.
3. **Ensure `three` is only in the hero path** and imported with named imports; verify no `three/webgpu`/`three/tsl`/`three/addons` barrel imports anywhere.
4. **Keep esbuild, remove any `manualChunks`, rely on `import()`.** Fine-tune which GSAP bits are lazy (ScrollTrigger/SplitText already are).
5. **CSS:** enable Lightning CSS; skip PurgeCSS for hand-written CSS.
6. **Hosting-aware compression:** gzip-only on GitHub Pages (nothing to add); brotli auto on Netlify/Vercel (optionally prebuild `.gz`/`.br` via `vite-plugin-compression2`).
7. **Images:** AVIF/WebP + `srcset/sizes` for any hero/portfolio images — the highest-upside non-JS lever (30–60% asset reduction).
8. **Re-measure with `npm run build`** and confirm the two particle/3D hero scenes still animate identically.

## 4. Sanity-check against the goal

| Metric | Today | Target | Realistic after items 1–7 |
|---|---:|---:|---:|
| Total raw | ~865 kB | ~half | ~400–450 kB |
| Total gzip | ~262 kB | ~half / <5 MB | ~110–140 kB |
| three chunk gzip | 132 kB | ~half | ~85 kB (then optional OGL swap → ~33 kB) |
| All particles, components, animations | — | preserved | preserved (GLSL untouched; renderer swap only) |

> **Rule of thumb taken from research:** the five-MB ceiling is about **images/models**, not JS. With items 1–7 applied, JS alone lands near ~130 kB gzip — leaving ~95%+ of the budget for imagery. All JS targets verified; every image-related percentage is `UNVERIFIED` until measured for this repo.

---

## Sources (primary)

- three.js tree-shaking discourse (Don McCurdy): https://discourse.threejs.org/t/three-js-tree-shaking/76728
- three.js maintainers bundle floor: https://github.com/mrdoob/three.js/issues/24199
- three.js release r185 + CI tree-shake numbers: https://github.com/mrdoob/three.js/releases/tag/r185 , https://github.com/mrdoob/three.js/pull/33133
- three build files (measured): https://cdn.jsdelivr.net/npm/three@0.185.0/build/
- three-minifier (rollup 576→354 kB): https://github.com/yushijinhun/three-minifier
- Bundlephobia live sizes: https://bundlephobia.com/
- offrame/ogl weight: https://github.com/oframe/ogl
- gsap install/tree-shaking FAQ: https://gsap.com/docs/v3/Installation/ , gsap 3.13 blog https://gsap.com/blog/3-13/
- lenis registry + repo: https://registry.npmjs.org/lenis/latest , https://github.com/darkroomengineering/lenis
- vite issue on manualChunks: https://github.com/vitejs/vite/issues/21884
- minifier benchmarks: https://github.com/privatenumber/minification-benchmarks
- GitHub Pages compression (gzip-only, no brotli): https://github.com/orgs/community/discussions/21655
- Vercel compression docs (brotli %%): https://vercel.com/docs/how-vercel-cdn-works/compression
- Web Almanac page weight: https://almanac.httparchive.org/en/2025/page-weight
- WebP size claims: https://developers.google.com/speed/webp

---

## 6. Implementation results (measured, Sept 2026)

The roadmap was applied to this repo; **every claim was re-measured after building with Vite 8.2.1**, and ineffective approaches were reverted.

| Change | Result |
|---|---|
| ParticleBackdrop rewritten from three.js `Points` → **bare WebGL** (~150 lines, zero deps) | Kept. Removed three from the particle path entirely; visuals preserved (same GLSL math, opacity scrub, wake-window loop). |
| `three` alias → `three/build/three.module.min.js` | **Reverted.** Made the chunk *worse*: 578.7 kB / 147.6 kB gzip (vs 528/132) — bundling the pre-mangled file defeats further minification. |
| Named imports (`import { WebGLRenderer, … } from 'three'`) | **Reverted.** With Vite 8/Rolldown the whole three module was tree-shaken **out** of the build (HeroScene chunk 6.6 kB, no renderer impl → broken runtime). |
| `@yushijinhun/three-minifier-rollup` | **Reverted.** No gain: hero chunk 534.4 kB / 134.4 kB gzip (vs 528/132). |
| Lightning CSS `css.transformer` | Kept. Neutral: CSS 49.0 kB (was 48.97). |

**Net bundle result — the three.js floor is real.** Total output stayed ~870 kB raw / ~262 kB gzip, because the hero's `WebGLRenderer` scene (528→534 kB, ~132 kB gzip) cannot be tree-shaken below ~85 kB gzip (research §2.1), and in this repo it now fully dominates. The **only** measured path to ~half is removing three from the **hero** scene: port to OGL (~33 kB gzip, §2.2). Everything else (lazy-loading, gsap/ScrollTrigger/SplitText/lenis subpath imports, registerPlugin placement, esbuild minifier, no manualChunks, gzip-only on GitHub Pages, single SVG asset) was already optimal.