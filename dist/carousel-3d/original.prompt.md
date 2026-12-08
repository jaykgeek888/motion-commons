# 3D Card Carousel

A ring of cards with drag, inertia and snap. Interaction: drag.

- Ready-made file: [original.html](./original.html) (download it and open it in any browser)
- Preview: ![3D Card Carousel](../../public/thumbs/carousel-3d.webp)

Paste the prompt below into ChatGPT, Claude, Gemini or any coding AI. Replace the {{PLACEHOLDERS}} with your own details first.

```text
Build a single, self-contained HTML file (inline CSS and JavaScript, no frameworks, no external assets) for a website hero/section.

Brand: {{BRAND NAME}}
What they offer: {{PRODUCT OR SERVICE}}
Audience: {{TARGET AUDIENCE}}
Colour palette: {{2–4 COLOURS}}
Tone of voice: {{e.g. warm, playful, premium}}

Signature motion — "3D Card Carousel":
Place 8–10 product cards on a cylinder using CSS rotateY + translateZ inside a perspective container. Support pointer drag with velocity tracking, inertial spin with friction, snapping to the nearest card, arrow keys and wheel. Dim and blur cards by depth, and show the front card's name and price below.

Requirements:
- Write real copy for this brand (headline, supporting line, call to action). No lorem ipsum.
- Draw visuals with CSS, SVG or Canvas so the page works with no image files; if photos would help, use clearly marked placeholders.
- Responsive from 360px to wide desktop.
- Honour prefers-reduced-motion with a calm static fallback.
- Keep animation frame-rate independent (time-based, not frame-based).
- Interactive controls must be keyboard accessible and have visible focus states.
```
