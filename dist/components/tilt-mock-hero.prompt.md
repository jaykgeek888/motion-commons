# Unfolding Screen Hero

A product screen lies tilted back and stands up as you scroll. Group: Heroes and backgrounds.

- Ready-made file: [tilt-mock-hero.html](./tilt-mock-hero.html)

Replace the {{PLACEHOLDERS}}, then paste this into any coding AI.

```text
Build this UI component as one self-contained HTML file with inline CSS and JavaScript, no frameworks and no external assets.

Component: "Unfolding Screen Hero". A product screen lies tilted back and stands up as you scroll.

How it works:
A SaaS-style hero where a product screenshot (here a drawn mock window with a sidebar, chart bars and rows) starts rotated back about 32 degrees on the X axis under a perspective, slightly scaled down. Scroll progress through the first 60% of the viewport height drives it to flat: rotateX to 0, scale to 1, shadow from long and soft to short. Compute progress in a requestAnimationFrame-throttled scroll handler and write one custom property. The chart bars grow once it is nearly flat. Static and flat under reduced motion.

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
