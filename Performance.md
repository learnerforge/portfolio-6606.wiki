# Performance

The site is tuned to feel **buttery on mobile, long-battery on desktop, and survivable on ≤ 4 GB RAM machines**. Everything below has been applied and verified in `v2.0.0`.

## How much memory does it use per load?

**Over the wire (gzip), first view ≈ 104 kB JS:**

| Chunk | Raw | Gzip | When |
| --- | --- | --- | --- |
| index (app + sections) | 136.7 kB | 50.5 kB | always |
| gsap | 70.0 kB | 27.4 kB | always |
| ScrollTrigger | 42.8 kB | 17.5 kB | always |
| lenis | 18.6 kB | 5.4 kB | fine-pointer, ≥ 4 GB RAM only |
| SplitText | 7.1 kB | 3.3 kB | hero intro only |

**Lazy (never on low-RAM):**

| Chunk | Raw | Gzip | Condition |
| --- | --- | --- | --- |
| three.js + heroScene | 534 kB | ~134 kB | capable devices, 400 ms after mount |
| three.js + particleBackdrop | 531 kB | ~133 kB | banner in viewport |
| AiAssistant | 18.7 kB | 7.7 kB | on first use/idle |
| perfHud | 1.0 kB | 0.7 kB | `?mem=1` only |

**Runtime (measured via `?mem=1` or Chrome Task Manager → Shift+Esc):**

- JS heap typically **5–15 MB**
- 2 WebGL contexts (hero + banner backdrop) ≈ tens of MB GPU+RAM each — **both skipped on ≤ 4 GB RAM**
- Total tab: roughly **80–150 MB** on desktop, less on mobile after perf-lite cuts
- Custom cursor + reveals run at **~0 CPU when idle** (requestAnimationFrame stops)

## Device-profile guards

[`src/utils/device.js`](https://github.com/learnerforge/portfolio-6606/blob/main/src/utils/device.js) returns a cached, once-resolved profile:

| Flag | Source |
| --- | --- |
| `reduced` | `prefers-reduced-motion` |
| `coarse` | `(pointer: coarse)` |
| `fine` | `(pointer: fine)` |
| `lowRam` | `navigator.deviceMemory ≤ 4` |
| `touchRange` | `(any-hover: none)` |

The entire site reads compositional flags from this one module so behavior stays consistent:

### Low-RAM (`lowRam`)
- **No Lenis** — native scroll is smoother than transform-based smoothing on weak CPUs (`useSmoothScroll.js`)
- **No WebGL** — hero scene and particle backdrop never import three.js (`HeroSection.vue`, `ProjectsSection.vue`)
- **No magnetic buttons** (`App.vue initMagnetic`)
- **Reduced reveal motion** — distance 14 px, no blur (`useReveal.js`)
- `<html>` gets **`.perf-lite`** class → lighter nav blur, no orb animation, grain hidden

### Touch / coarse pointer
- **No Lenis, no custom cursor** (native scroll + native cursor)
- Lower webgl pixel ratio capped at 1
- Small orbs (30–34vw), lighter blur budget
- 44px touch targets (nav CTA, burger)

### Reduced motion
- All animations/transitions killed to 0.01 ms
- No Lenis, no cursor, no SplitText, no magnetic
- Auroras frozen (static)

## `.perf-lite` CSS budget

Applied on `<html>` when `lowRam || coarse || reduced`:

```css
.perf-lite { --blur-nav: 8px; --glass-blur-sm: 5px; }
.perf-lite .aurora .orb { filter: blur(18px); animation: none !important; }
.perf-lite .grain { display: none; }
```

## On-demand rendering

- **Custom cursor** stops its rAF ~150 ms after the last mouse move (and while the ring isn't converging).
- **Hero WebGL** stops rendering when out of viewport (IntersectionObserver, 50 px margin) or tab hidden; restarts on demand.
- **WebGL context loss** is handled: `webglcontextlost` halts the loop; `webglcontextrestored` re-renders.
- **SplitText chars are reverted** once the hero intro finishes (no lingering DOM split).

## Measuring & debugging

1. **In-page HUD** — open with `https://…/?mem=1`. Shows: JS heap, device RAM, DOM nodes, canvas count, FPS. Zero cost when absent.
2. **Chrome DevTools → Task Manager** (`Shift+Esc`) — Memory column for per-tab totals.
3. **Performance monitor** panel for live CPU/FPS curves.
4. **`npm run smoke`** echoes final chunk sizes.

## Anatomy of the current blur budget

| Surface | Desktop | Mobile/coarse | `.perf-lite` |
| --- | --- | --- | --- |
| Nav backdrop `--blur-nav` | 20 px | 10 px | 8 px |
| Cards `--glass-blur-sm` | 8 px | 6 px | 5 px |
| Aurora orbs | 44 px | 30 px | 18 px |

## Trade-offs & future work

- **Merging the two WebGL contexts** (hero + banner) into one would cut context overhead ~50%.
- **Pre-blurred radial-gradient textures** instead of live `filter: blur()` would move blur off the compositor.
- **`content-visibility` / `contain`** was deliberately *not* used (breaks ScrollTrigger measurements) — revisit only if bundled into layout containment.
- next likely win: **static-blur orbs as `<canvas>`** behind the scenes for a fixed compositing cost.