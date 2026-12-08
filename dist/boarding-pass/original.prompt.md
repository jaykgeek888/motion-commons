# Boarding Pass

A boarding pass flips down into view and its stub tears away. Interaction: click.

- Ready-made file: [original.html](./original.html) (download it and open it in any browser)
- Preview: ![Boarding Pass](../../public/thumbs/boarding-pass.webp)

Paste the prompt below into ChatGPT, Claude, Gemini or any coding AI. Replace the {{PLACEHOLDERS}} with your own details first.

```text
Build a single, self-contained HTML file (inline CSS and JavaScript, no frameworks, no external assets) for a website hero/section.

Brand: {{BRAND NAME}}
What they offer: {{PRODUCT OR SERVICE}}
Audience: {{TARGET AUDIENCE}}
Colour palette: {{2–4 COLOURS}}
Tone of voice: {{e.g. warm, playful, premium}}

Signature motion — "Boarding Pass":
A ticket card swings down from a rotateX(-70deg) start with an overshoot ease. A dashed route line carries a small plane across on a loop; the destination code comes from the first trip in the content. Tear the stub rotates and slides the stub away along the perforation; clicking again prints a new one.

Requirements:
- Write real copy for this brand (headline, supporting line, call to action). No lorem ipsum.
- Draw visuals with CSS, SVG or Canvas so the page works with no image files; if photos would help, use clearly marked placeholders.
- Responsive from 360px to wide desktop.
- Honour prefers-reduced-motion with a calm static fallback.
- Keep animation frame-rate independent (time-based, not frame-based).
- Interactive controls must be keyboard accessible and have visible focus states.
```
