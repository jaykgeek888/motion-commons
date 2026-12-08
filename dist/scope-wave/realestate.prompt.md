# Oscilloscope Hero (Real estate style)

A phosphor trace draws Lissajous figures you can tune. Interaction: drag.

- Ready-made file: [realestate.html](./realestate.html) (download it and open it in any browser)
- Preview: ![Oscilloscope Hero](../../public/thumbs/scope-wave--realestate.webp)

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

Signature motion — "Oscilloscope Hero":
An oscilloscope panel beside hero copy. Canvas 2D draws a graticule and a Lissajous curve (x = sin(a t + phase), y = sin(b t)) in three passes of decreasing width for a phosphor glow, and wipes each frame with a translucent fill so the trace leaves an afterglow. Two range inputs set a and b with live outputs; the values ease toward the inputs so the figure morphs. When untouched for a few seconds, the knobs drift on their own. Reduced motion redraws slowly without the afterglow.

Requirements:
- Write real copy for this brand (headline, supporting line, call to action). No lorem ipsum.
- Draw visuals with CSS, SVG or Canvas so the page works with no image files; if photos would help, use clearly marked placeholders.
- Responsive from 360px to wide desktop.
- Honour prefers-reduced-motion with a calm static fallback.
- Keep animation frame-rate independent (time-based, not frame-based).
- Interactive controls must be keyboard accessible and have visible focus states.
```
