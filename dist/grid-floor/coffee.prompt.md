# Glowing Grid Floor (Coffee roaster style)

A glowing grid floor slides towards the horizon. Interaction: pointer.

- Ready-made file: [coffee.html](./coffee.html) (download it and open it in any browser)
- Preview: ![Glowing Grid Floor](../../public/thumbs/grid-floor--coffee.webp)

Paste the prompt below into ChatGPT, Claude, Gemini or any coding AI. It is pre-filled for the fictional brand in this style: swap in your own details.

```text
Build a single, self-contained HTML file (inline CSS and JavaScript, no frameworks, no external assets) for a website hero/section.

Brand: Ember Roasters
What they offer: Single-origin beans roasted every Tuesday and on your doorstep by Friday.
Audience: Small-batch roastery
Colour palette: #1c1411, #f4e9dc, #e0873a, #c9b49a
Tone of voice: coffee roaster, bold and moody

Visual style (from the "Coffee roaster" variant; adapt freely):
- Typography: serif display headings, weight 600; system font stacks only.
- Dark background #1c1411, text #f4e9dc, accents #e0873a and #c9b49a.
- Illustrations: flat inline SVG icons with thick dark outlines on soft tinted square boards (dots, stripes or an arch behind), one per product.

Signature motion — "Glowing Grid Floor":
A glowing grid floor slides towards the horizon. A full-screen WebGL fragment shader (a single triangle covering the screen) behind hero content. Uniforms: resolution, time, smoothed pointer and three palette colours. Render at about 60% resolution, fall back to a CSS gradient without WebGL, and draw one still frame under reduced motion. Put colours in custom properties at the top, keep it keyboard accessible, and give a calm static version under prefers-reduced-motion.

Requirements:
- Write real copy for this brand (headline, supporting line, call to action). No lorem ipsum.
- Draw visuals with CSS, SVG or Canvas so the page works with no image files; if photos would help, use clearly marked placeholders.
- Responsive from 360px to wide desktop.
- Honour prefers-reduced-motion with a calm static fallback.
- Keep animation frame-rate independent (time-based, not frame-based).
- Interactive controls must be keyboard accessible and have visible focus states.
```
