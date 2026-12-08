# Standing Screen (Record label style)

A product screen lies tilted back and stands up as you scroll. Interaction: scroll.

- Ready-made file: [music.html](./music.html) (download it and open it in any browser)
- Preview: ![Standing Screen](../../public/thumbs/tilt-mock--music.webp)

Paste the prompt below into ChatGPT, Claude, Gemini or any coding AI. It is pre-filled for the fictional brand in this style: swap in your own details.

```text
Build a single, self-contained HTML file (inline CSS and JavaScript, no frameworks, no external assets) for a website hero/section.

Brand: Low Tide Records
What they offer: Pressed on heavyweight vinyl, mastered for headphones, released when they are ready.
Audience: Independent label · est. 2011
Colour palette: #121019, #f6f1ff, #ff5c8a, #ffb347
Tone of voice: record label, bold and moody

Visual style (from the "Record label" variant; adapt freely):
- Typography: uppercase, sans-serif display headings, weight 800; system font stacks only.
- Dark background #121019, text #f6f1ff, accents #ff5c8a and #ffb347.
- Illustrations: flat inline SVG icons with thick dark outlines on soft tinted square boards (dots, stripes or an arch behind), one per product.

Signature motion — "Standing Screen":
A SaaS-style hero where a product screenshot (here a drawn mock window with a sidebar, chart bars and rows) starts rotated back about 32 degrees on the X axis under a perspective, slightly scaled down. Scroll progress through the first 60% of the viewport height drives it to flat: rotateX to 0, scale to 1, shadow from long and soft to short. Compute progress in a requestAnimationFrame-throttled scroll handler and write one custom property. The chart bars grow once it is nearly flat. Static and flat under reduced motion.

Requirements:
- Write real copy for this brand (headline, supporting line, call to action). No lorem ipsum.
- Draw visuals with CSS, SVG or Canvas so the page works with no image files; if photos would help, use clearly marked placeholders.
- Responsive from 360px to wide desktop.
- Honour prefers-reduced-motion with a calm static fallback.
- Keep animation frame-rate independent (time-based, not frame-based).
- Interactive controls must be keyboard accessible and have visible focus states.
```
