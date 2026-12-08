# Floating Picture Tiles (Fintech app style)

Picture tiles hover around the headline and drift away from the pointer. Interaction: pointer.

- Ready-made file: [fintech.html](./fintech.html) (download it and open it in any browser)
- Preview: ![Floating Picture Tiles](../../public/thumbs/float-tiles--fintech.webp)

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

Signature motion — "Floating Picture Tiles":
A hero with a centred headline surrounded by eight floating tiles of different sizes, each given a depth from 0.2 to 1. Every tile has a CSS bobbing animation with its own duration and delay on an inner element, while the outer element is translated by the smoothed pointer offset times its depth, in the opposite direction, plus a tiny rotation. Farther tiles are smaller and slightly blurred. Tiles are decorative (aria-hidden) and are hidden or reduced to four below 700px so the text is never crowded. Static under reduced motion.

Requirements:
- Write real copy for this brand (headline, supporting line, call to action). No lorem ipsum.
- Draw visuals with CSS, SVG or Canvas so the page works with no image files; if photos would help, use clearly marked placeholders.
- Responsive from 360px to wide desktop.
- Honour prefers-reduced-motion with a calm static fallback.
- Keep animation frame-rate independent (time-based, not frame-based).
- Interactive controls must be keyboard accessible and have visible focus states.
```
