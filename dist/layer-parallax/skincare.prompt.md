# Layered Landscape (Skincare brand style)

Hills, trees and a sun slide at different depths as you move. Interaction: pointer.

- Ready-made file: [skincare.html](./skincare.html) (download it and open it in any browser)
- Preview: ![Layered Landscape](../../public/thumbs/layer-parallax--skincare.webp)

Paste the prompt below into ChatGPT, Claude, Gemini or any coding AI. It is pre-filled for the fictional brand in this style: swap in your own details.

```text
Build a single, self-contained HTML file (inline CSS and JavaScript, no frameworks, no external assets) for a website hero/section.

Brand: Dew Lab
What they offer: Five-ingredient formulas made in small batches, tested on people and never on animals.
Audience: Clean skincare, clinically tested
Colour palette: #f7f1ee, #2e2523, #e7a593, #8fb3a0
Tone of voice: skincare brand, warm and friendly

Visual style (from the "Skincare brand" variant; adapt freely):
- Typography: serif display headings, weight 400; system font stacks only.
- Light background #f7f1ee, text #2e2523, accents #e7a593 and #8fb3a0.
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
