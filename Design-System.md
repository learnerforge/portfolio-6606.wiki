# Design System

All styling lives in a single token-driven file: [`src/styles/main.css`](https://github.com/learnerforge/portfolio-6606/blob/main/src/styles/main.css). Components consume **tokens only** — no hard-coded colors in `.vue` files — so the whole design re-themes from one attribute change.

## Theming model

```css
:root { /* EVERYTHING (structure + light/Paper values) */ }
[data-theme='dark'] { /* overrides only color tokens (Nebula) */ }
```

The theme is set on `<html data-theme="…">` by [`useTheme.js`](https://github.com/learnerforge/portfolio-6606/blob/main/src/composables/useTheme.js) and persisted to `localStorage['portfolio.theme']`, falling back to `prefers-color-scheme` (default dark). A `.theme-transition` class cross-fades colors for 700 ms.

| | **Paper** (light) | **Nebula** (dark) |
| --- | --- | --- |
| Canvas | `#f6f7fb` | `#07070f` |
| Surface (raised) | `#ffffff` | `#10101d` |
| Text primary | `#14152a` | `#f3f1ff` |
| Accent | `#6c3ef7` (violet) | `#38bdf8` (cyan) |
| Gradient | `#2563eb → #7c3aed → #ec4899` | `#38bdf8 → #818cf8 → #e879f9` |
| Favicon/meta theme-color | `#f6f7fb` | `#07070f` |

## Token categories

- **Surfaces** — `--canvas`, `--canvas-alt`, `--canvas-raised`, `--fill-hover`, `--fill-sunken`, `--surface-card`
- **Translucent materials** — `--nav-material`, `--material-sat`, `--glass-blur-sm`, `--blur-nav`, (mobile media queries drop blur values)
- **Glyphs** — `--text-primary/secondary/tertiary/placeholder/disabled/on-accent`
- **Accent** — `--accent`, `--accent-hover`, `--accent-press`, `--accent-link`, `--accent-tint`, `--accent-hair`, `--glow`
- **Semantic** — `--sys-orange/-green/-purple/-pink/-red/-teal/-gray`
- **Hairlines** — `--hairline` (0.10 alpha), `--hairline-strong` (0.20), `--hairline-faint`, `--separator`
- **Shadows** — `--shadow-sm/md/lg/glass` tinted per theme
- **Gradients** — `--grad` (decorative), `--grad-dark`, `--grad-text`, `--grad-soft`, plus button fills `--btn-fill`/`-press`/`-hover`
- **Aurora orbs** — `--orb-a/-b/-c` (blurred ambient light blobs)
- **Typography** — font stacks (system only: SF Pro / Segoe UI / Roboto), full type scale, leading, weights, tracking
- **Spacing** — 8 pt grid `--space-1` … `--space-24`
- **Radii** — `--radius-sm` (10px) … `--radius-2xl` (32px), `--radius-pill`
- **Focus** — `--focus-width` (3px), `--focus-offset` (4px), `--focus-color`, `--focus-ring`
- **Motion** — durations (`--duration-fast/base/slow/slower`) + easing curves (`--ease-out`, `--ease-spring`, `--ease-apple`, …)
- **Layout** — `--apple-nav-h` (52px), `--content` (980px), `--content-wide` (1200px)
- **z-index layers** — see below

## z-index layer system

Coherent stacking via tokens (in `main.css`), replaces magic numbers everywhere it matters:

| Token | Value | Used by |
| --- | --- | --- |
| `--z-base` | 0 | page content |
| `--z-content` | 1 | lifted content in cards |
| `--z-sticky` | 100 | nav |
| `--z-progress` | 105 | scroll progress bar |
| `--z-backtop` | 110 | back-to-top |
| `--z-dock` | 120 | floating dock |
| `--z-ai` | 130 | AI assistant |
| `--z-overlay` | 200 | modal backdrop |
| `--z-menu` | 250 | mobile nav sheet |
| `--z-grain` | 9990 | film grain |
| `--z-cursor` | 2147483000 | custom cursor |

## Buttons

Four variants in `main.css`:

- **`.btn`** — primary gradient pill (44px) using `--btn-fill`, white text (`--text-on-accent`). This is the safest, always-passing contrast path.
- **`.btn-primary`** — same as `.btn` (alias for semantic clarity).
- **`.btn-ghost`** — translucent `--fill-sunken`, `--text-primary`, `1px solid var(--hairline-strong)`. Used for secondary actions (e.g. hero "Get in Touch", modal close, contact network links).
- **`.btn-plain`** — transparent inline link with an animated underline (`currentColor`).

States: `:hover` (lift shadow, or `--fill-hover` on ghost), `:active` (press gradient + scale 0.98), `:focus-visible` (focus ring) — see [[Accessibility]].

> **Rule of thumb:** a *primary* call-to-action should be `.btn-primary` (gradient + white). Ghost borders must be at least `--hairline-strong` (0.20 alpha) to stay visible. Never reintroduce hard-coded hex in components — use `--btn-fill` / `--text-on-accent`.

## Typography

- **Display** — `-apple-system, 'SF Pro Display', 'Helvetica Neue', 'Segoe UI', Roboto`
- **Body** — `'SF Pro Text', …` same stack
- **Mono** — `ui-monospace, 'SF Mono', 'IBM Plex Mono', Menlo, Consolas`

No webfonts are downloaded (SEO/performance). Type scale runs from `--text-caption` (12px) to `--text-display-xxl` (96px), with section headings using `clamp()` for fluid hero sizes.

## Icon set

All icons are **inline SVG** in a single component [`IconSet.vue`](https://github.com/learnerforge/portfolio-6606/blob/main/src/components/IconSet.vue): 24×24 viewBox, 1.6 stroke, round caps/joins, `name` + `size` props. No icon library dependency, one cohesive visual language. Adding an icon = adding one `<path>` string to the `ICONS` map.

## Accessibility notes baked into the system

- Default `:focus-visible` outlines on all interactive elements (see [[Accessibility]])
- Contrast-safe button gradient chosen so white text clears 4.5:1 on every stop (see the contrast matrix in [[Accessibility]])
- Pastel `--grad` is used **decoratively only** (dots, underlines, index bars); text must always use its darker pair (`.text-gradient` uses `--grad-text`)
- Backdrop blur values drop under `(max-width: 768px, pointer: coarse)` and further under `.perf-lite` (see [[Performance]])