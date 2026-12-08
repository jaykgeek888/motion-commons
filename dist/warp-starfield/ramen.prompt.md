# Warp Speed Launch (Restaurant style)

Stars stream towards you; hold the button to stretch them. Interaction: click.

- Ready-made file: [ramen.html](./ramen.html) (download it and open it in any browser)
- Preview: ![Warp Speed Launch](../../public/thumbs/warp-starfield--ramen.webp)

Paste the prompt below into ChatGPT, Claude, Gemini or any coding AI. It is pre-filled for the fictional brand in this style: swap in your own details.

```text
Build a single, self-contained HTML file (inline CSS and JavaScript, no frameworks, no external assets) for a website hero/section.

Brand: Okan Noodle Bar
What they offer: Hand-pulled noodles, slow pork broth and small plates until midnight, six nights a week.
Audience: Noodle bar · walk-ins welcome
Colour palette: #f6ecd9, #2a1a14, #d8412f, #f0b429
Tone of voice: restaurant, warm and friendly

Visual style (from the "Restaurant" variant; adapt freely):
- Typography: uppercase, condensed sans-serif display headings, weight 800; system font stacks only.
- Light background #f6ecd9, text #2a1a14, accents #d8412f and #f0b429.
- Illustrations: flat inline SVG icons with thick dark outlines on soft tinted square boards (dots, stripes or an arch behind), one per product.

Signature motion — "Warp Speed Launch":
Canvas 2D starfield: about 420 stars with x, y in -1..1 and a depth z that decreases over time; project each with perspective around a vanishing point that eases towards the pointer, and draw a line from last frame's position to this one so faster stars streak. Recycle stars that pass the viewer or leave the screen. A press-and-hold button (pointer, Space or Enter) eases the speed up about tenfold and back. One still frame under reduced motion.

Requirements:
- Write real copy for this brand (headline, supporting line, call to action). No lorem ipsum.
- Draw visuals with CSS, SVG or Canvas so the page works with no image files; if photos would help, use clearly marked placeholders.
- Responsive from 360px to wide desktop.
- Honour prefers-reduced-motion with a calm static fallback.
- Keep animation frame-rate independent (time-based, not frame-based).
- Interactive controls must be keyboard accessible and have visible focus states.
```
