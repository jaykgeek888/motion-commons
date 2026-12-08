# Honeycomb Pulse (Yoga studio style)

A honeycomb of faint cells where random ones light up, and more wake under the pointer. Interaction: pointer.

- Ready-made file: [yoga.html](./yoga.html) (download it and open it in any browser)
- Preview: ![Honeycomb Pulse](../../public/thumbs/hex-pulse--yoga.webp)

Paste the prompt below into ChatGPT, Claude, Gemini or any coding AI. It is pre-filled for the fictional brand in this style: swap in your own details.

```text
Build a single, self-contained HTML file (inline CSS and JavaScript, no frameworks, no external assets) for a website hero/section.

Brand: Still Studio
What they offer: Small heated and unheated classes in a sunlit room above the market, every day from 6am.
Audience: Yoga & breathwork
Colour palette: #eef0e8, #2d3328, #9a8bc4, #d49a6a
Tone of voice: yoga studio, warm and friendly

Visual style (from the "Yoga studio" variant; adapt freely):
- Typography: serif display headings, weight 400; system font stacks only.
- Light background #eef0e8, text #2d3328, accents #9a8bc4 and #d49a6a.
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
