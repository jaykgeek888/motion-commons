# Stacking Scroll Cards

Cards pin and pile up as you scroll, each shrinking under the next. Group: Cards and galleries.

- Ready-made file: [stack-scroll-cards.html](./stack-scroll-cards.html)

Replace the {{PLACEHOLDERS}}, then paste this into any coding AI.

```text
Build this UI component as one self-contained HTML file with inline CSS and JavaScript, no frameworks and no external assets.

Component: "Stacking Scroll Cards". Cards pin and pile up as you scroll, each shrinking under the next.

How it works:
A scroll section where cards stack. Each card is position: sticky with a top offset that grows by 18px per card so the edges of earlier cards stay visible. On scroll (throttled with requestAnimationFrame), compute for each card how far the next card has travelled over it and use that 0 to 1 value to scale it down to 0.9 and darken it with a brightness filter. Use transform-origin at the top centre. Under reduced motion keep the sticky stacking but skip the scaling.

Make it mine:
- Brand or product: {{BRAND NAME}}
- Colours: {{2–4 COLOURS}}
- Where it goes: {{e.g. the top of my pricing page}}
- Write real labels and copy for this brand. No lorem ipsum.

Requirements:
- Put the colours in CSS custom properties at the top so they are easy to change.
- Responsive from 360px wide to a large desktop.
- Keyboard accessible with visible focus states; use real buttons, links and inputs.
- Honour prefers-reduced-motion with a calm static version.
- Time-based animation (not frame-based), and no layout shift when it starts.
```
