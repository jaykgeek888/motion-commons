# Fill Line (Fintech app style)

A glass fills with liquid as you scroll, sloshing as it goes. Interaction: scroll.

- Ready-made file: [fintech.html](./fintech.html) (download it and open it in any browser)
- Preview: ![Fill Line](../../public/thumbs/liquid-fill--fintech.webp)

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

Signature motion — "Fill Line":
Pin a split layout: copy with a big percentage counter on one side, a Canvas glass on the other. Scroll sets the fill level; the surface is two summed sine waves whose amplitude is driven by how fast the level changes (damped). Add rising bubbles, a foam line and floating ice, clipped to the glass shape.

Requirements:
- Write real copy for this brand (headline, supporting line, call to action). No lorem ipsum.
- Draw visuals with CSS, SVG or Canvas so the page works with no image files; if photos would help, use clearly marked placeholders.
- Responsive from 360px to wide desktop.
- Honour prefers-reduced-motion with a calm static fallback.
- Keep animation frame-rate independent (time-based, not frame-based).
- Interactive controls must be keyboard accessible and have visible focus states.
```
