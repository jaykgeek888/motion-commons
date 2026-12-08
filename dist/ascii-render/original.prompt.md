# Text-Mode 3D

A spinning 3D object drawn entirely in characters. Interaction: pointer.

- Ready-made file: [original.html](./original.html) (download it and open it in any browser)
- Preview: ![Text-Mode 3D](../../public/thumbs/ascii-render.webp)

Paste the prompt below into ChatGPT, Claude, Gemini or any coding AI. Replace the {{PLACEHOLDERS}} with your own details first.

```text
Build a single, self-contained HTML file (inline CSS and JavaScript, no frameworks, no external assets) for a website hero/section.

Brand: {{BRAND NAME}}
What they offer: {{PRODUCT OR SERVICE}}
Audience: {{TARGET AUDIENCE}}
Colour palette: {{2–4 COLOURS}}
Tone of voice: {{e.g. warm, playful, premium}}

Signature motion — "Text-Mode 3D":
Render a rotating 3D shape (torus or the brand's simple logo form) into a <pre> grid of characters with a z-buffer and Lambert lighting mapped to a ramp like " .,:;=+*#%@". Pointer position steers the rotation with damping. Monospace headline on a dark terminal palette.

Requirements:
- Write real copy for this brand (headline, supporting line, call to action). No lorem ipsum.
- Draw visuals with CSS, SVG or Canvas so the page works with no image files; if photos would help, use clearly marked placeholders.
- Responsive from 360px to wide desktop.
- Honour prefers-reduced-motion with a calm static fallback.
- Keep animation frame-rate independent (time-based, not frame-based).
- Interactive controls must be keyboard accessible and have visible focus states.
```
