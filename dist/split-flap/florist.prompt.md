# Split-Flap Board (Florist style)

A departure board flips letter by letter through destinations. Interaction: load.

- Ready-made file: [florist.html](./florist.html) (download it and open it in any browser)
- Preview: ![Split-Flap Board](../../public/thumbs/split-flap--florist.webp)

Paste the prompt below into ChatGPT, Claude, Gemini or any coding AI. It is pre-filled for the fictional brand in this style: swap in your own details.

```text
Build a single, self-contained HTML file (inline CSS and JavaScript, no frameworks, no external assets) for a website hero/section.

Brand: Wild Stem
What they offer: Loose, seasonal bouquets grown within fifty miles and delivered by bike the same day.
Audience: Seasonal flowers, delivered
Colour palette: #fbf4f1, #2c2520, #e05a6d, #6c9a57
Tone of voice: florist, warm and friendly

Visual style (from the "Florist" variant; adapt freely):
- Typography: serif display headings, weight 400; system font stacks only.
- Light background #fbf4f1, text #2c2520, accents #e05a6d and #6c9a57.
- Illustrations: flat inline SVG icons with thick dark outlines on soft tinted square boards (dots, stripes or an arch behind), one per product.

Signature motion — "Split-Flap Board":
Build a departure board of character cells (16 columns × 5 rows). Each cell has a top and bottom half; when its target changes it steps one character at a time through a fixed alphabet every ~70 ms, and each step drops a top flap with a quick rotateX(-90deg) animation. Rows show the brand's destinations or products plus a time; every few seconds the list shifts by one and the clock advances. Under reduced motion cells jump straight to their target.

Requirements:
- Write real copy for this brand (headline, supporting line, call to action). No lorem ipsum.
- Draw visuals with CSS, SVG or Canvas so the page works with no image files; if photos would help, use clearly marked placeholders.
- Responsive from 360px to wide desktop.
- Honour prefers-reduced-motion with a calm static fallback.
- Keep animation frame-rate independent (time-based, not frame-based).
- Interactive controls must be keyboard accessible and have visible focus states.
```
