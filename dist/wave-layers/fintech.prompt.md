# Rolling Sea Layers (Fintech app style)

Four layers of sea roll along the bottom at different speeds. CSS only. Interaction: load.

- Ready-made file: [fintech.html](./fintech.html) (download it and open it in any browser)
- Preview: ![Rolling Sea Layers](../../public/thumbs/wave-layers--fintech.webp)

Paste the prompt below into ChatGPT, Claude, Gemini or any coding AI. It is pre-filled for the fictional brand in this style: swap in your own details.

```text
Build a single, self-contained HTML file (inline CSS and JavaScript, no frameworks, no external assets) for a website hero/section.

Brand: Pocketful
What they offer: Pocketful splits every payment into tax, savings and spending the moment it lands.
Audience: Banking for freelancers
Colour palette: #f2f5ef, #0f1f17, #13b26b, #3954ff
Tone of voice: fintech app, warm and friendly

Visual style (from the "Fintech app" variant; adapt freely):
- Typography: sans-serif display headings, weight 700; system font stacks only.
- Light background #f2f5ef, text #0f1f17, accents #13b26b and #3954ff.
- Illustrations: flat inline SVG icons with thick dark outlines on soft tinted square boards (dots, stripes or an arch behind), one per product.

Signature motion — "Rolling Sea Layers":
A CSS-only seaside hero. Four wave layers are stacked at the bottom; each is an element with a repeating inline-SVG wave as its background, sized so one tile is 50% of a 200%-wide strip, and animated with translateX from 0 to -50% so the loop is seamless. Layers differ in colour, height, duration (18s down to 7s) and direction. A small drawn boat rides the second layer with a gentle rotate-and-rise loop, and a sun sits behind the headline. All animation stops under reduced motion.

Requirements:
- Write real copy for this brand (headline, supporting line, call to action). No lorem ipsum.
- Draw visuals with CSS, SVG or Canvas so the page works with no image files; if photos would help, use clearly marked placeholders.
- Responsive from 360px to wide desktop.
- Honour prefers-reduced-motion with a calm static fallback.
- Keep animation frame-rate independent (time-based, not frame-based).
- Interactive controls must be keyboard accessible and have visible focus states.
```
