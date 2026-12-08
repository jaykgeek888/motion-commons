# Aurora Shader Hero (Record label style)

A WebGL aurora background that follows the cursor. Interaction: pointer.

- Ready-made file: [music.html](./music.html) (download it and open it in any browser)
- Preview: ![Aurora Shader Hero](../../public/thumbs/shader-hero--music.webp)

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

Signature motion — "Aurora Shader Hero":
Render a full-screen WebGL fragment shader of domain-warped fbm noise shaped into aurora bands in the brand palette, with a soft glow following the smoothed pointer. Render at reduced resolution for speed, provide a CSS gradient fallback when WebGL is unavailable, and stop animating under prefers-reduced-motion. Hero copy, badge and CTA sit on top.

Requirements:
- Write real copy for this brand (headline, supporting line, call to action). No lorem ipsum.
- Draw visuals with CSS, SVG or Canvas so the page works with no image files; if photos would help, use clearly marked placeholders.
- Responsive from 360px to wide desktop.
- Honour prefers-reduced-motion with a calm static fallback.
- Keep animation frame-rate independent (time-based, not frame-based).
- Interactive controls must be keyboard accessible and have visible focus states.
```
