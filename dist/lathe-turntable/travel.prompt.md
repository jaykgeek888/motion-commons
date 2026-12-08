# Potter's Wheel Spin (Travel agency style)

A lathe-turned object you can spin and re-shape. Interaction: drag.

- Ready-made file: [travel.html](./travel.html) (download it and open it in any browser)
- Preview: ![Potter's Wheel Spin](../../public/thumbs/lathe-turntable--travel.webp)

Paste the prompt below into ChatGPT, Claude, Gemini or any coding AI. It is pre-filled for the fictional brand in this style: swap in your own details.

```text
Build a single, self-contained HTML file (inline CSS and JavaScript, no frameworks, no external assets) for a website hero/section.

Brand: Far Shore Trips
What they offer: Hand-planned trips for groups of twelve, with local guides who actually live there.
Audience: Small-group adventures
Colour palette: #fff6ea, #13304a, #ff7a45, #1fa3a3
Tone of voice: travel agency, warm and friendly

Visual style (from the "Travel agency" variant; adapt freely):
- Typography: sans-serif display headings, weight 800; system font stacks only.
- Light background #fff6ea, text #13304a, accents #ff7a45 and #1fa3a3.
- Illustrations: flat inline SVG icons with thick dark outlines on soft tinted square boards (dots, stripes or an arch behind), one per product.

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
