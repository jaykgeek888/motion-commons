# Grid Beam Launch (Bakery style)

A quiet grid with pulses of light running along its lines. Interaction: load.

- Ready-made file: [bakery.html](./bakery.html) (download it and open it in any browser)
- Preview: ![Grid Beam Launch](../../public/thumbs/grid-beams--bakery.webp)

Paste the prompt below into ChatGPT, Claude, Gemini or any coding AI. It is pre-filled for the fictional brand in this style: swap in your own details.

```text
Build a single, self-contained HTML file (inline CSS and JavaScript, no frameworks, no external assets) for a website hero/section.

Brand: Crumb & Co.
What they offer: Sourdough, laminated pastry and celebration cakes baked fresh every morning.
Audience: Neighbourhood bakery since 2016
Colour palette: #fbf3e6, #3a2418, #e2913a, #d9577a
Tone of voice: bakery, warm and friendly

Visual style (from the "Bakery" variant; adapt freely):
- Typography: rounded sans-serif display headings, weight 800; system font stacks only.
- Light background #fbf3e6, text #3a2418, accents #e2913a and #d9577a.
- Illustrations: flat inline SVG icons with thick dark outlines on soft tinted square boards (dots, stripes or an arch behind), one per product.

Signature motion — "Grid Beam Launch":
Canvas 2D: draw a faint square grid, then about 14 beams, each a short gradient stroke with a glow that travels along one grid line (horizontal or vertical, either direction) at its own speed and respawns on a new line when it leaves the screen. Fade the canvas at the edges with a radial mask. Time-based motion; a single static frame under reduced motion. Centre the headline and an email sign-up over it.

Requirements:
- Write real copy for this brand (headline, supporting line, call to action). No lorem ipsum.
- Draw visuals with CSS, SVG or Canvas so the page works with no image files; if photos would help, use clearly marked placeholders.
- Responsive from 360px to wide desktop.
- Honour prefers-reduced-motion with a calm static fallback.
- Keep animation frame-rate independent (time-based, not frame-based).
- Interactive controls must be keyboard accessible and have visible focus states.
```
