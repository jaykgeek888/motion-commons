# Developing Snapshots (Bakery style)

Instant photos drop onto a table and develop into colour. Interaction: click.

- Ready-made file: [bakery.html](./bakery.html) (download it and open it in any browser)
- Preview: ![Developing Snapshots](../../public/thumbs/polaroid-develop--bakery.webp)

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

Signature motion — "Developing Snapshots":
Drop four instant-photo cards onto a table one after another with a springy ease and slight rotations. Each photo starts murky (sepia, dark, low contrast, blurred) and develops to full colour over ~4.5 s via a CSS filter transition. Clicking a photo shakes it, restarts its development and brings it to the top of the pile. Handwritten captions use the product names.

Requirements:
- Write real copy for this brand (headline, supporting line, call to action). No lorem ipsum.
- Draw visuals with CSS, SVG or Canvas so the page works with no image files; if photos would help, use clearly marked placeholders.
- Responsive from 360px to wide desktop.
- Honour prefers-reduced-motion with a calm static fallback.
- Keep animation frame-rate independent (time-based, not frame-based).
- Interactive controls must be keyboard accessible and have visible focus states.
```
