# Liquid Metal Hero (Bakery style)

A WebGL background that moves like slow liquid metal. Interaction: pointer.

- Ready-made file: [bakery.html](./bakery.html) (download it and open it in any browser)
- Preview: ![Liquid Metal Hero](../../public/thumbs/mercury-flow--bakery.webp)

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

Signature motion — "Liquid Metal Hero":
A full-screen WebGL fragment shader behind hero copy. Build a height field from four rounds of domain-warped sine waves, take its slope to fake a surface normal, and use that normal to pick between three metal colours with thin bright bands and a small specular highlight, so it reads as liquid chrome. The smoothed pointer shifts the field slightly. Render at about 60% resolution, fall back to a CSS gradient without WebGL, and draw one still frame under prefers-reduced-motion.

Requirements:
- Write real copy for this brand (headline, supporting line, call to action). No lorem ipsum.
- Draw visuals with CSS, SVG or Canvas so the page works with no image files; if photos would help, use clearly marked placeholders.
- Responsive from 360px to wide desktop.
- Honour prefers-reduced-motion with a calm static fallback.
- Keep animation frame-rate independent (time-based, not frame-based).
- Interactive controls must be keyboard accessible and have visible focus states.
```
