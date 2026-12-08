# Printing Receipt

A receipt prints line by line out of a small printer. Interaction: load.

- Ready-made file: [original.html](./original.html) (download it and open it in any browser)
- Preview: ![Printing Receipt](../../public/thumbs/receipt.webp)

Paste the prompt below into ChatGPT, Claude, Gemini or any coding AI. Replace the {{PLACEHOLDERS}} with your own details first.

```text
Build a single, self-contained HTML file (inline CSS and JavaScript, no frameworks, no external assets) for a website hero/section.

Brand: {{BRAND NAME}}
What they offer: {{PRODUCT OR SERVICE}}
Audience: {{TARGET AUDIENCE}}
Colour palette: {{2–4 COLOURS}}
Tone of voice: {{e.g. warm, playful, premium}}

Signature motion — "Printing Receipt":
A printer slot with a paper strip under it. The receipt is built from the brand and its first four items with prices, then a total; lines are added one at a time with a short drop-in, so the paper grows from the slot. A zigzag clip-path forms the torn edge. Print another reprints it.

Requirements:
- Write real copy for this brand (headline, supporting line, call to action). No lorem ipsum.
- Draw visuals with CSS, SVG or Canvas so the page works with no image files; if photos would help, use clearly marked placeholders.
- Responsive from 360px to wide desktop.
- Honour prefers-reduced-motion with a calm static fallback.
- Keep animation frame-rate independent (time-based, not frame-based).
- Interactive controls must be keyboard accessible and have visible focus states.
```
