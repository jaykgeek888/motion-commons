# Bokeh Glow (Bakery style)

Out-of-focus discs of light drift up behind the headline. Interaction: load.

- Ready-made file: [bakery.html](./bakery.html) (download it and open it in any browser)
- Preview: ![Bokeh Glow](../../public/thumbs/bokeh-drift--bakery.webp)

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

Signature motion — "Bokeh Glow":
A Canvas 2D background of soft bokeh discs in three depth layers. Each disc is a radial gradient; near discs are larger, blurrier (smaller bright core) and drift faster. They float upwards and wrap, twinkle gently, and shift with the smoothed pointer by an amount proportional to depth, giving parallax. Additive blending over a dark background. COUNT and HUES are editable. One still frame under reduced motion.

Requirements:
- Write real copy for this brand (headline, supporting line, call to action). No lorem ipsum.
- Draw visuals with CSS, SVG or Canvas so the page works with no image files; if photos would help, use clearly marked placeholders.
- Responsive from 360px to wide desktop.
- Honour prefers-reduced-motion with a calm static fallback.
- Keep animation frame-rate independent (time-based, not frame-based).
- Interactive controls must be keyboard accessible and have visible focus states.
```
