# Blooming Flower (Real estate style)

A flower unfurls ring by ring, turns, then folds shut again. Interaction: load.

- Ready-made file: [realestate.html](./realestate.html) (download it and open it in any browser)
- Preview: ![Blooming Flower](../../public/thumbs/petal-bloom--realestate.webp)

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

Signature motion — "Blooming Flower":
An inline SVG flower beside hero copy, built in script from three rings of bezier petals (outer ring first). Each petal scales open from its base with an overshoot, ring by ring with a small per-petal stagger, holds open while the whole flower turns slowly, then folds back and repeats. Pure CSS keyframes driven by per-petal custom properties (angle, ring, index, twist). Reduced motion shows it fully open and still.

Requirements:
- Write real copy for this brand (headline, supporting line, call to action). No lorem ipsum.
- Draw visuals with CSS, SVG or Canvas so the page works with no image files; if photos would help, use clearly marked placeholders.
- Responsive from 360px to wide desktop.
- Honour prefers-reduced-motion with a calm static fallback.
- Keep animation frame-rate independent (time-based, not frame-based).
- Interactive controls must be keyboard accessible and have visible focus states.
```
