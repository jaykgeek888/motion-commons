# Floating Picture Tiles (Coffee roaster style)

Picture tiles hover around the headline and drift away from the pointer. Interaction: pointer.

- Ready-made file: [coffee.html](./coffee.html) (download it and open it in any browser)
- Preview: ![Floating Picture Tiles](../../public/thumbs/float-tiles--coffee.webp)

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
