# Accessibility

Targets: **WCAG 2.1 AA** — ≥ 4.5:1 for normal text, ≥ 3:1 for large text / UI components. The design system was audited with a scripted contrast pass; every interactive pair below is **verified in the current tokens**.

## Contrast matrix (verified)

| Element | Theme | Pair | Ratio |
| --- | --- | --- | --- |
| Body text `--text-primary` on canvas | both | `#14152a` / `#f6f7fb` → `#f3f1ff` / `#07070f` | ≥ 15:1 |
| `--text-secondary` | light | `#4c4f78` on `#f6f7fb` | 7.27:1 |
| `--text-secondary` | dark | `#a5a6cf` on `#07070f` | 8.56:1 |
| `--text-tertiary` | light | `#67698c` on `#ffffff` | **4.93:1** |
| `--text-tertiary` | dark | `#8789b2` on card | **5.6:1** |
| `--text-placeholder` | light | `#6a6d97` | **4.94:1** |
| `--text-placeholder` | dark | `#7f81ac` | **4.94:1** |
| Primary button (`--btn-fill`) + white text | light | gradient `#2563eb→#7c3aed→#db2777` | 5.17 / 5.70 / 4.60 |
| Primary button + white text | dark | gradient `#0369a1→#4f46e5→#a21caf` | 5.93 / 6.29 / 6.32 |
| Link `--accent-link` on canvas | dark | `#5cc8ff` | 10.67:1 |
| Link `--accent-link` on canvas | light | `#6a3df0` | 5.54:1 |

Notes baked into the system:

- The old `:hover` brightness boost (`filter: brightness(1.1)`) was **removed** because it dropped the light-theme gradient's rose stop to **3.83:1**. Hover now uses shadow only.
- White-on-gradient surfaces (nav glyph, AI avatar/bubbles/send, edu badge) all use `--btn-fill` (verified), not the *pastel decorative* `--grad`.
- Ghost buttons must keep at least `--hairline-strong` border (0.20 alpha) so the boundary stays visible.

## Focus

- `:focus-visible` gets `outline: none` and a **3px `--focus-offset` ring** via `--focus-ring` (buttons, nav links, dock items, cards, FAB, back-top).
- Keyboard-visible focus is never suppressed via `outline: 0` alone.
- The AI assistant panel restores focus to its trigger when closed (see [[AI Assistant]]).

## Non-color signals

- **Nav active state**: color change **plus** an animated underline (`::after` scaleX) — not color-only.
- **Theme toggle**: icon swaps sun/moon; `aria-label` announces action.
- **Links open in new tab** carry `rel="noopener"` and are links (not divs).

## Reduced motion

`prefers-reduced-motion: reduce` triggers a **universal kill-switch**:

- Every animated/transitioned property forced to `0.01ms`
- Lenis disabled → native scroll
- Custom cursor disabled; SplitText intro disabled (static title)
- Auroras frozen (no continuous animation)
- Reveal distance → 0, blur → 0, duration → 0

This is checked at module load AND via `matchMedia` in each composable, so nothing expensive even initializes.

## Touch & fine-pointer

- **38+ px hit areas** enforced by `@media (pointer: coarse)` (nav CTA, burger, back-top) so mobile tap targets are comfortable.
- Fullscreen mobile menu (z-250) is a real `<nav>` with links, `Escape`-to-close, focusable links, scroll lock behind.
- Custom cursor is **never** shown on touch devices; the OS cursor takes over with a `cursor: default` fallback.

## Landmarks & semantics

- Single `<main>` for sections; nav, footer, floating dock identified by roles/labels.
- `aria-hidden="true"` on purely decorative elements (aurora, grain, custom cursor, HUD).
- `aria-label`s on icon-only buttons (theme toggle, burger, back-to-top, AI FAB).
- All icons are `<svg>` with `aria-hidden` + text beside them; icons never carry meaning alone.
- Boot overlay is removed once mounted (no screen-reader noise).

## Future / known gaps

- Consider `skip-to-content` link for keyboard users landing straight in nav.
- The typewriter role text is announced via a timed region? — currently implicit; a polite live region on `.hero-role` is a small, safe improvement.