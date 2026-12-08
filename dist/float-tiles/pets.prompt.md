# Floating Picture Tiles (Pet supplies style)

Picture tiles hover around the headline and drift away from the pointer. Interaction: pointer.

- Ready-made file: [pets.html](./pets.html) (download it and open it in any browser)
- Preview: ![Floating Picture Tiles](../../public/thumbs/float-tiles--pets.webp)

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
