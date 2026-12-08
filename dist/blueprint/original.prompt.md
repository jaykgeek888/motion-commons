# Blueprint Draw

A floor plan draws itself wall by wall, then names the rooms. Interaction: load.

- Ready-made file: [original.html](./original.html) (download it and open it in any browser)
- Preview: ![Blueprint Draw](../../public/thumbs/blueprint.webp)

Paste the prompt below into ChatGPT, Claude, Gemini or any coding AI. Replace the {{PLACEHOLDERS}} with your own details first.

```text
Build a single, self-contained HTML file (inline CSS and JavaScript, no frameworks, no external assets) for a website hero/section.

Brand: {{BRAND NAME}}
What they offer: {{PRODUCT OR SERVICE}}
Audience: {{TARGET AUDIENCE}}
Colour palette: {{2–4 COLOURS}}
Tone of voice: {{e.g. warm, playful, premium}}

Signature motion — "Blueprint Draw":
On a blueprint grid background, draw an SVG floor plan by animating stroke-dashoffset from each path's length to 0: thick walls first, then dashed door swings, then furniture outlines, each staggered. Then fade in the room labels one by one, hold, and loop. Reduced motion shows the finished plan.

Requirements:
- Write real copy for this brand (headline, supporting line, call to action). No lorem ipsum.
- Draw visuals with CSS, SVG or Canvas so the page works with no image files; if photos would help, use clearly marked placeholders.
- Responsive from 360px to wide desktop.
- Honour prefers-reduced-motion with a calm static fallback.
- Keep animation frame-rate independent (time-based, not frame-based).
- Interactive controls must be keyboard accessible and have visible focus states.
```
