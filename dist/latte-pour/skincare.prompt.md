# Latte Art Pour (Skincare brand style)

Milk pours into a cup and draws a tulip in the crema. Interaction: load.

- Ready-made file: [skincare.html](./skincare.html) (download it and open it in any browser)
- Preview: ![Latte Art Pour](../../public/thumbs/latte-pour--skincare.webp)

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

Signature motion — "Latte Art Pour":
Draw a top-down cup on Canvas 2D: saucer, rim and a radial crema gradient. On a ~9 s loop, a wobbling milk stream drops three foam blobs one after another; each new pour pushes the earlier ones forward, then one thin line is pulled through the middle to turn them into a tulip. Fade and repeat; a button pours again. Reduced motion shows the finished tulip.

Requirements:
- Write real copy for this brand (headline, supporting line, call to action). No lorem ipsum.
- Draw visuals with CSS, SVG or Canvas so the page works with no image files; if photos would help, use clearly marked placeholders.
- Responsive from 360px to wide desktop.
- Honour prefers-reduced-motion with a calm static fallback.
- Keep animation frame-rate independent (time-based, not frame-based).
- Interactive controls must be keyboard accessible and have visible focus states.
```
