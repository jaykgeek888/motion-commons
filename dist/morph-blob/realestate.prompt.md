# Shape Shifter (Real estate style)

A soft shape behind the headline slowly changes outline and colour. Interaction: load.

- Ready-made file: [realestate.html](./realestate.html) (download it and open it in any browser)
- Preview: ![Shape Shifter](../../public/thumbs/morph-blob--realestate.webp)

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

Signature motion — "Shape Shifter":
A hero with a single animated blob drawn as an SVG path. Place eight control points evenly around a circle; each point's radius oscillates with its own sine phase and speed. Every frame, compute the points and join them into a closed smooth path using midpoint quadratic curves, then set the path's d attribute. Fill with a two-stop gradient whose angle rotates slowly, and offset the whole shape a little towards the smoothed pointer. A second, fainter copy rotated 180 degrees adds depth. Time-based, paused when hidden, still under reduced motion.

Requirements:
- Write real copy for this brand (headline, supporting line, call to action). No lorem ipsum.
- Draw visuals with CSS, SVG or Canvas so the page works with no image files; if photos would help, use clearly marked placeholders.
- Responsive from 360px to wide desktop.
- Honour prefers-reduced-motion with a calm static fallback.
- Keep animation frame-rate independent (time-based, not frame-based).
- Interactive controls must be keyboard accessible and have visible focus states.
```
