# Rolling Sea Layers (Pet supplies style)

Four layers of sea roll along the bottom at different speeds. CSS only. Interaction: load.

- Ready-made file: [pets.html](./pets.html) (download it and open it in any browser)
- Preview: ![Rolling Sea Layers](../../public/thumbs/wave-layers--pets.webp)

Paste the prompt below into ChatGPT, Claude, Gemini or any coding AI. It is pre-filled for the fictional brand in this style: swap in your own details.

```text
Build a single, self-contained HTML file (inline CSS and JavaScript, no frameworks, no external assets) for a website hero/section.

Brand: Good Boy Supply
What they offer: Vet-approved food, chew-proof toys and treats made in our own kitchen.
Audience: Treats, toys and good food
Colour palette: #fff4e3, #2b2118, #f26b3a, #3a8dde
Tone of voice: pet supplies, warm and friendly

Visual style (from the "Pet supplies" variant; adapt freely):
- Typography: rounded sans-serif display headings, weight 800; system font stacks only.
- Light background #fff4e3, text #2b2118, accents #f26b3a and #3a8dde.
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
