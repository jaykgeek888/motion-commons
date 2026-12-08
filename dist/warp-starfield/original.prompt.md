# Warp Speed Launch

Stars stream towards you; hold the button to stretch them. Interaction: click.

- Ready-made file: [original.html](./original.html) (download it and open it in any browser)
- Preview: ![Warp Speed Launch](../../public/thumbs/warp-starfield.webp)

Paste the prompt below into ChatGPT, Claude, Gemini or any coding AI. Replace the {{PLACEHOLDERS}} with your own details first.

```text
Build a single, self-contained HTML file (inline CSS and JavaScript, no frameworks, no external assets) for a website hero/section.

Brand: {{BRAND NAME}}
What they offer: {{PRODUCT OR SERVICE}}
Audience: {{TARGET AUDIENCE}}
Colour palette: {{2–4 COLOURS}}
Tone of voice: {{e.g. warm, playful, premium}}

Signature motion — "Warp Speed Launch":
Canvas 2D starfield: about 420 stars with x, y in -1..1 and a depth z that decreases over time; project each with perspective around a vanishing point that eases towards the pointer, and draw a line from last frame's position to this one so faster stars streak. Recycle stars that pass the viewer or leave the screen. A press-and-hold button (pointer, Space or Enter) eases the speed up about tenfold and back. One still frame under reduced motion.

Requirements:
- Write real copy for this brand (headline, supporting line, call to action). No lorem ipsum.
- Draw visuals with CSS, SVG or Canvas so the page works with no image files; if photos would help, use clearly marked placeholders.
- Responsive from 360px to wide desktop.
- Honour prefers-reduced-motion with a calm static fallback.
- Keep animation frame-rate independent (time-based, not frame-based).
- Interactive controls must be keyboard accessible and have visible focus states.
```
