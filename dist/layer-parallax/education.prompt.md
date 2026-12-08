# Layered Landscape (Kids learning style)

Hills, trees and a sun slide at different depths as you move. Interaction: pointer.

- Ready-made file: [education.html](./education.html) (download it and open it in any browser)
- Preview: ![Layered Landscape](../../public/thumbs/layer-parallax--education.webp)

Paste the prompt below into ChatGPT, Claude, Gemini or any coding AI. It is pre-filled for the fictional brand in this style: swap in your own details.

```text
Build a single, self-contained HTML file (inline CSS and JavaScript, no frameworks, no external assets) for a website hero/section.

Brand: Brightpath
What they offer: Hands-on coding, science and reading clubs taught by real teachers in small groups.
Audience: After-school clubs for ages 6–12
Colour palette: #fffbea, #1f2340, #ff6b4a, #4b7bff
Tone of voice: kids learning, warm and friendly

Visual style (from the "Kids learning" variant; adapt freely):
- Typography: rounded sans-serif display headings, weight 800; system font stacks only.
- Light background #fffbea, text #1f2340, accents #ff6b4a and #4b7bff.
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
