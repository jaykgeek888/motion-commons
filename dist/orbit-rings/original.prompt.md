# Orbiting Features

Labelled chips circle a centre mark on turning rings. CSS only. Interaction: load.

- Ready-made file: [original.html](./original.html) (download it and open it in any browser)
- Preview: ![Orbiting Features](../../public/thumbs/orbit-rings.webp)

Paste the prompt below into ChatGPT, Claude, Gemini or any coding AI. Replace the {{PLACEHOLDERS}} with your own details first.

```text
Build a single, self-contained HTML file (inline CSS and JavaScript, no frameworks, no external assets) for a website hero/section.

Brand: {{BRAND NAME}}
What they offer: {{PRODUCT OR SERVICE}}
Audience: {{TARGET AUDIENCE}}
Colour palette: {{2–4 COLOURS}}
Tone of voice: {{e.g. warm, playful, premium}}

Signature motion — "Orbiting Features":
Three concentric rings turn at different speeds, the middle one in reverse. Chips are placed on a ring with rotate(angle) translateX(radius) rotate(-angle) and counter-rotated with the same duration so the labels stay upright. Size everything in em from one font-size so the system scales with the viewport. Hovering pauses the motion. No JavaScript; static under reduced motion. Copy and a call to action sit beside it, above it on phones.

Requirements:
- Write real copy for this brand (headline, supporting line, call to action). No lorem ipsum.
- Draw visuals with CSS, SVG or Canvas so the page works with no image files; if photos would help, use clearly marked placeholders.
- Responsive from 360px to wide desktop.
- Honour prefers-reduced-motion with a calm static fallback.
- Keep animation frame-rate independent (time-based, not frame-based).
- Interactive controls must be keyboard accessible and have visible focus states.
```
