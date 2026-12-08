# Honeycomb Pulse Hero

A honeycomb of faint cells where random ones light up, and more wake under the pointer. Group: Heroes and backgrounds.

- Ready-made file: [hex-pulse-hero.html](./hex-pulse-hero.html)

Replace the {{PLACEHOLDERS}}, then paste this into any coding AI.

```text
Build this UI component as one self-contained HTML file with inline CSS and JavaScript, no frameworks and no external assets.

Component: "Honeycomb Pulse Hero". A honeycomb of faint cells where random ones light up, and more wake under the pointer.

How it works:
A hero background of hexagonal cells on a canvas. Cell centres are precomputed for the current size; each has a glow value that decays every frame. A timer lights a random cell a few times a second, and pointer movement lights the cell under it and, more faintly, its neighbours, so a fading trail follows the pointer. Cells are stroked as faint outlines and filled with the accent colour in proportion to their glow. The loop pauses off-screen and in hidden tabs; under reduced motion only the static outline grid is drawn. Text sits above in HTML over a soft radial fade for legibility.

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
