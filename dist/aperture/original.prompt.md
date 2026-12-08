# Camera Aperture Reveal

Scroll opens a camera iris to reveal the hero photo. Interaction: scroll.

- Ready-made file: [original.html](./original.html) (download it and open it in any browser)
- Preview: ![Camera Aperture Reveal](../../public/thumbs/aperture.webp)

Paste the prompt below into ChatGPT, Claude, Gemini or any coding AI. Replace the {{PLACEHOLDERS}} with your own details first.

```text
Build a single, self-contained HTML file (inline CSS and JavaScript, no frameworks, no external assets) for a website hero/section.

Brand: {{BRAND NAME}}
What they offer: {{PRODUCT OR SERVICE}}
Audience: {{TARGET AUDIENCE}}
Colour palette: {{2–4 COLOURS}}
Tone of voice: {{e.g. warm, playful, premium}}

Signature motion — "Camera Aperture Reveal":
Pin a full-screen stage in a 240vh scroll track. Over the hero photo, draw nine SVG iris blades: each is a quadrilateral whose inner edge sits on a circle; as scroll progress grows, the circle widens and the blades rotate together, opening the hole. Show the f-stop stepping from f/22 to f/1.4, and fade the headline in once the lens is open.

Requirements:
- Write real copy for this brand (headline, supporting line, call to action). No lorem ipsum.
- Draw visuals with CSS, SVG or Canvas so the page works with no image files; if photos would help, use clearly marked placeholders.
- Responsive from 360px to wide desktop.
- Honour prefers-reduced-motion with a calm static fallback.
- Keep animation frame-rate independent (time-based, not frame-based).
- Interactive controls must be keyboard accessible and have visible focus states.
```
