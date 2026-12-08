# Orbiting Features (Real estate style)

Labelled chips circle a centre mark on turning rings. CSS only. Interaction: load.

- Ready-made file: [realestate.html](./realestate.html) (download it and open it in any browser)
- Preview: ![Orbiting Features](../../public/thumbs/orbit-rings--realestate.webp)

Paste the prompt below into ChatGPT, Claude, Gemini or any coding AI. It is pre-filled for the fictional brand in this style: swap in your own details.

```text
Build a single, self-contained HTML file (inline CSS and JavaScript, no frameworks, no external assets) for a website hero/section.

Brand: Hearthline Homes
What they offer: Local agents, honest valuations and a fixed fee whether your home sells in a week or a season.
Audience: Independent estate agents
Colour palette: #f4f1ea, #1d2b2a, #1f6f5c, #d9a441
Tone of voice: real estate, warm and friendly

Visual style (from the "Real estate" variant; adapt freely):
- Typography: serif display headings, weight 600; system font stacks only.
- Light background #f4f1ea, text #1d2b2a, accents #1f6f5c and #d9a441.
- Illustrations: flat inline SVG icons with thick dark outlines on soft tinted square boards (dots, stripes or an arch behind), one per product.

Signature motion — "Orbiting Features":
Three concentric rings turn at different speeds, the middle one in reverse. Chips are placed on a ring with rotate(angle) translateX(radius) rotate(-angle) and counter-rotated with the same duration so the labels stay upright. Size everything in em from one font-size so the system scales with the viewport. Hovering pauses the motion. No JavaScript; static under reduced motion. Copy and a call to action sit beside it, above it on phones.

Requirements:
- Write real copy for this brand (headline, supporting line, call to action). No lorem ipsum.
- Draw visuals with CSS, SVG or Canvas so the page works with no image files; if photos would help, use clearly marked placeholders.
- Responsive from 360px to wide desktop.
- Honour prefers-reduced-motion with a calm static fallback.
- Keep animation frame-rate independent (time-based, not frame-based).
- Interactive controls must be keyboard accessible and have visible focus states.
```
