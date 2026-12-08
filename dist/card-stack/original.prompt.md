# Stacked Cards

Sticky cards pile up; each one shrinks as the next covers it. Interaction: scroll.

- Ready-made file: [original.html](./original.html) (download it and open it in any browser)
- Preview: ![Stacked Cards](../../public/thumbs/card-stack.webp)

Paste the prompt below into ChatGPT, Claude, Gemini or any coding AI. Replace the {{PLACEHOLDERS}} with your own details first.

```text
Build a single, self-contained HTML file (inline CSS and JavaScript, no frameworks, no external assets) for a website hero/section.

Brand: {{BRAND NAME}}
What they offer: {{PRODUCT OR SERVICE}}
Audience: {{TARGET AUDIENCE}}
Colour palette: {{2–4 COLOURS}}
Tone of voice: {{e.g. warm, playful, premium}}

Signature motion — "Stacked Cards":
A sequence of large rounded cards, each position:sticky with a slightly increasing top offset. Measure how far the next card overlaps the current one and scale it down a little, nudge it up and darken it. Each card has a number, title, text and an illustration area.

Requirements:
- Write real copy for this brand (headline, supporting line, call to action). No lorem ipsum.
- Draw visuals with CSS, SVG or Canvas so the page works with no image files; if photos would help, use clearly marked placeholders.
- Responsive from 360px to wide desktop.
- Honour prefers-reduced-motion with a calm static fallback.
- Keep animation frame-rate independent (time-based, not frame-based).
- Interactive controls must be keyboard accessible and have visible focus states.
```
