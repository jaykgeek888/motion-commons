# Bokeh Glow (SaaS startup style)

Out-of-focus discs of light drift up behind the headline. Interaction: load.

- Ready-made file: [saas.html](./saas.html) (download it and open it in any browser)
- Preview: ![Bokeh Glow](../../public/thumbs/bokeh-drift--saas.webp)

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
