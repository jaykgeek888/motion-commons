# Potter's Wheel Spin

A lathe-turned object you can spin and re-shape. Interaction: drag.

- Ready-made file: [original.html](./original.html) (download it and open it in any browser)
- Preview: ![Potter's Wheel Spin](../../public/thumbs/lathe-turntable.webp)

Paste the prompt below into ChatGPT, Claude, Gemini or any coding AI. Replace the {{PLACEHOLDERS}} with your own details first.

```text
Build a single, self-contained HTML file (inline CSS and JavaScript, no frameworks, no external assets) for a website hero/section.

Brand: {{BRAND NAME}}
What they offer: {{PRODUCT OR SERVICE}}
Audience: {{TARGET AUDIENCE}}
Colour palette: {{2–4 COLOURS}}
Tone of voice: {{e.g. warm, playful, premium}}

Signature motion — "Potter's Wheel Spin":
Generate a 3D object by sweeping a 2D radius profile around the vertical axis (a lathe) and render it on Canvas as flat-shaded quads with back-face culling and depth sort. Drag spins it with inertia; buttons switch between profiles and the shape morphs smoothly. Add a turntable shadow and a coloured glaze band.

Requirements:
- Write real copy for this brand (headline, supporting line, call to action). No lorem ipsum.
- Draw visuals with CSS, SVG or Canvas so the page works with no image files; if photos would help, use clearly marked placeholders.
- Responsive from 360px to wide desktop.
- Honour prefers-reduced-motion with a calm static fallback.
- Keep animation frame-rate independent (time-based, not frame-based).
- Interactive controls must be keyboard accessible and have visible focus states.
```
