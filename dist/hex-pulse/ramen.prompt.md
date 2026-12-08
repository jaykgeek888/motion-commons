# Honeycomb Pulse (Restaurant style)

A honeycomb of faint cells where random ones light up, and more wake under the pointer. Interaction: pointer.

- Ready-made file: [ramen.html](./ramen.html) (download it and open it in any browser)
- Preview: ![Honeycomb Pulse](../../public/thumbs/hex-pulse--ramen.webp)

Paste the prompt below into ChatGPT, Claude, Gemini or any coding AI. It is pre-filled for the fictional brand in this style: swap in your own details.

```text
Build a single, self-contained HTML file (inline CSS and JavaScript, no frameworks, no external assets) for a website hero/section.

Brand: Okan Noodle Bar
What they offer: Hand-pulled noodles, slow pork broth and small plates until midnight, six nights a week.
Audience: Noodle bar · walk-ins welcome
Colour palette: #f6ecd9, #2a1a14, #d8412f, #f0b429
Tone of voice: restaurant, warm and friendly

Visual style (from the "Restaurant" variant; adapt freely):
- Typography: uppercase, condensed sans-serif display headings, weight 800; system font stacks only.
- Light background #f6ecd9, text #2a1a14, accents #d8412f and #f0b429.
- Illustrations: flat inline SVG icons with thick dark outlines on soft tinted square boards (dots, stripes or an arch behind), one per product.

Signature motion — "Honeycomb Pulse":
A hero background of hexagonal cells on a canvas. Cell centres are precomputed for the current size; each has a glow value that decays every frame. A timer lights a random cell a few times a second, and pointer movement lights the cell under it and, more faintly, its neighbours, so a fading trail follows the pointer. Cells are stroked as faint outlines and filled with the accent colour in proportion to their glow. The loop pauses off-screen and in hidden tabs; under reduced motion only the static outline grid is drawn. Text sits above in HTML over a soft radial fade for legibility.

Requirements:
- Write real copy for this brand (headline, supporting line, call to action). No lorem ipsum.
- Draw visuals with CSS, SVG or Canvas so the page works with no image files; if photos would help, use clearly marked placeholders.
- Responsive from 360px to wide desktop.
- Honour prefers-reduced-motion with a calm static fallback.
- Keep animation frame-rate independent (time-based, not frame-based).
- Interactive controls must be keyboard accessible and have visible focus states.
```
