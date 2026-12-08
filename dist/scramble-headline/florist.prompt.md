# Decoding Headline (Florist style)

The headline decodes from random characters and cycles phrases. Interaction: load.

- Ready-made file: [florist.html](./florist.html) (download it and open it in any browser)
- Preview: ![Decoding Headline](../../public/thumbs/scramble-headline--florist.webp)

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

Signature motion — "Decoding Headline":
A headline whose last line cycles through a list of phrases. Each phrase is revealed left to right: every character first shows random glyphs for about 260ms, then settles; unsettled glyphs are dimmer. After a pause the next phrase starts. A button skips ahead. Expose the first phrase to screen readers with aria-label so the scrambling is not read out, and show phrases instantly under reduced motion.

Requirements:
- Write real copy for this brand (headline, supporting line, call to action). No lorem ipsum.
- Draw visuals with CSS, SVG or Canvas so the page works with no image files; if photos would help, use clearly marked placeholders.
- Responsive from 360px to wide desktop.
- Honour prefers-reduced-motion with a calm static fallback.
- Keep animation frame-rate independent (time-based, not frame-based).
- Interactive controls must be keyboard accessible and have visible focus states.
```
