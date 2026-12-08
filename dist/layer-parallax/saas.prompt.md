# Layered Landscape (SaaS startup style)

Hills, trees and a sun slide at different depths as you move. Interaction: pointer.

- Ready-made file: [saas.html](./saas.html) (download it and open it in any browser)
- Preview: ![Layered Landscape](../../public/thumbs/layer-parallax--saas.webp)

Paste the prompt below into ChatGPT, Claude, Gemini or any coding AI. It is pre-filled for the fictional brand in this style: swap in your own details.

```text
Build a single, self-contained HTML file (inline CSS and JavaScript, no frameworks, no external assets) for a website hero/section.

Brand: Lumora
What they offer: Lumora turns raw events into answers your whole team can read, without a data engineer.
Audience: Product analytics for small teams
Colour palette: #0b0d1a, #eef0ff, #7c6bff, #3ee0c4
Tone of voice: saas startup, bold and moody

Visual style (from the "SaaS startup" variant; adapt freely):
- Typography: sans-serif display headings, weight 650; system font stacks only.
- Dark background #0b0d1a, text #eef0ff, accents #7c6bff and #3ee0c4.
- Illustrations: flat inline SVG icons with thick dark outlines on soft tinted square boards (dots, stripes or an arch behind), one per product.

Signature motion — "Layered Landscape":
A parallax landscape hero drawn in inline SVG: sky gradient, sun, far hills, mid hills with trees, and a near ridge. Each layer has a depth factor; pointer movement shifts layers horizontally and slightly vertically in proportion to depth, with exponential smoothing, and page scroll moves nearer layers up faster. Use transforms only and oversize the layers so edges never show. The headline sits in the sky. On touch devices use the scroll effect alone; under reduced motion keep it static.

Requirements:
- Write real copy for this brand (headline, supporting line, call to action). No lorem ipsum.
- Draw visuals with CSS, SVG or Canvas so the page works with no image files; if photos would help, use clearly marked placeholders.
- Responsive from 360px to wide desktop.
- Honour prefers-reduced-motion with a calm static fallback.
- Keep animation frame-rate independent (time-based, not frame-based).
- Interactive controls must be keyboard accessible and have visible focus states.
```
