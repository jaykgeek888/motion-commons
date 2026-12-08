# Rising Embers (SaaS startup style)

Warm sparks drift up from the bottom and flicker out. Interaction: load.

- Ready-made file: [saas.html](./saas.html) (download it and open it in any browser)
- Preview: ![Rising Embers](../../public/thumbs/ember-rise--saas.webp)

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

Signature motion — "Rising Embers":
A canvas particle hero. Keep about 110 embers (scaled to the screen area), each with position, upward speed, a sway phase, size and lifetime. Each frame, move them up, sway with a sine, push them away from the pointer within about 120px, and draw with additive blending as soft radial dots whose colour cools from yellow to deep red as they age. Respawn at the bottom when they die. Add a warm radial glow at the base in CSS. Time-based, paused when hidden, one still frame under reduced motion.

Requirements:
- Write real copy for this brand (headline, supporting line, call to action). No lorem ipsum.
- Draw visuals with CSS, SVG or Canvas so the page works with no image files; if photos would help, use clearly marked placeholders.
- Responsive from 360px to wide desktop.
- Honour prefers-reduced-motion with a calm static fallback.
- Keep animation frame-rate independent (time-based, not frame-based).
- Interactive controls must be keyboard accessible and have visible focus states.
```
