# Rolling Dot Sea

A field of dots rolls like water and swells under the pointer. Interaction: pointer.

- Ready-made file: [original.html](./original.html) (download it and open it in any browser)
- Preview: ![Rolling Dot Sea](../../public/thumbs/dot-wave.webp)

Paste the prompt below into ChatGPT, Claude, Gemini or any coding AI. Replace the {{PLACEHOLDERS}} with your own details first.

```text
Build a single, self-contained HTML file (inline CSS and JavaScript, no frameworks, no external assets) for a website hero/section.

Brand: {{BRAND NAME}}
What they offer: {{PRODUCT OR SERVICE}}
Audience: {{TARGET AUDIENCE}}
Colour palette: {{2–4 COLOURS}}
Tone of voice: {{e.g. warm, playful, premium}}

Signature motion — "Rolling Dot Sea":
A canvas hero background made of a grid of dots about 26px apart. Each dot's radius comes from two sine waves travelling diagonally at different speeds plus a Gaussian bump around the smoothed pointer position; bigger dots are drawn in the accent colour, smaller ones in a faint neutral. Fade the field out towards the top with a mask so the headline stays readable. Time-based animation, device-pixel-ratio aware, paused when hidden, and a single still frame under reduced motion.

Requirements:
- Write real copy for this brand (headline, supporting line, call to action). No lorem ipsum.
- Draw visuals with CSS, SVG or Canvas so the page works with no image files; if photos would help, use clearly marked placeholders.
- Responsive from 360px to wide desktop.
- Honour prefers-reduced-motion with a calm static fallback.
- Keep animation frame-rate independent (time-based, not frame-based).
- Interactive controls must be keyboard accessible and have visible focus states.
```
