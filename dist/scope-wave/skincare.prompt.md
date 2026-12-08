# Oscilloscope Hero (Skincare brand style)

A phosphor trace draws Lissajous figures you can tune. Interaction: drag.

- Ready-made file: [skincare.html](./skincare.html) (download it and open it in any browser)
- Preview: ![Oscilloscope Hero](../../public/thumbs/scope-wave--skincare.webp)

Paste the prompt below into ChatGPT, Claude, Gemini or any coding AI. It is pre-filled for the fictional brand in this style: swap in your own details.

```text
Build a single, self-contained HTML file (inline CSS and JavaScript, no frameworks, no external assets) for a website hero/section.

Brand: Dew Lab
What they offer: Five-ingredient formulas made in small batches, tested on people and never on animals.
Audience: Clean skincare, clinically tested
Colour palette: #f7f1ee, #2e2523, #e7a593, #8fb3a0
Tone of voice: skincare brand, warm and friendly

Visual style (from the "Skincare brand" variant; adapt freely):
- Typography: serif display headings, weight 400; system font stacks only.
- Light background #f7f1ee, text #2e2523, accents #e7a593 and #8fb3a0.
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
