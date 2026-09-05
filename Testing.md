# Testing

There is deliberately **no unit-test framework** in this project — the surface is a static SPA whose correctness is mostly "does it build, mount, and keep its assumptions?" The repo ships a fast **smoke audit** plus a few manual checks.

## The smoke test

`npm run smoke` = `vite build --outDir dist-smoke --emptyOutDir && node smoke.mjs`

It builds a throwaway bundle (`dist-smoke/`) and `smoke.mjs` asserts five invariants against the output:

| Check | Reason |
| --- | --- |
| `dist-smoke/` exists | build didn't silently fail |
| `id="boot"` in index.html | boot overlay present before mount |
| `id="app"` in index.html | Vue mount point present |
| fonts wired | `SF Pro Text` + `Segoe UI` in the font stack |
| title set | exact `<title>` matches the SEO title |

Any FAIL exits non-zero — the `smoke` script fails.

It also **prints the emitted JS assets + sizes**, so you can eyeball the bundle budget after each change (see [[Performance]]).

## Extension points

Add a check to `smoke.mjs`:

```js
checks.push({ name: 'theme script present', ok: html.includes("localStorage.getItem('portfolio.theme')") })
```

## Manual QA checklist (before release)

- [ ] Both themes paint correctly (toggle in nav; reload persists `localStorage`)
- [ ] All sections reveal on scroll with `data-reveal`, including `data-stack` stagger
- [ ] Hero 3D appears on a desktop GPU; **not** on a ≤ 4 GB RAM device / reduced motion
- [ ] Project modal opens on card click; closes via ✕, overlay, and `Esc`
- [ ] Custom cursor tracks, grows over links, and stops at idle (~0 CPU)
- [ ] Assistant answers "show projects", "switch to paper", "what notes do you have", and a fallback
- [ ] Anchor nav (nav links → sections; dock items) lands with correct −84px offset
- [ ] Back-to-top appears after 560px, scroll progress bar tracks, marquee runs
- [ ] `?mem=1` shows a HUD with plausible heap/DOM/FPS and disappears without it
- [ ] Keyboard: Tab reaches focus rings; `Esc` closes menu/modal/assistant

## CI

The GitHub Pages workflow runs `npm run build` on push. If you want the smoke gate in CI too, add a job step:

```yaml
- name: Smoke audit
  run: npm run smoke
```

(it already builds, so you can drop the standalone `build` step).