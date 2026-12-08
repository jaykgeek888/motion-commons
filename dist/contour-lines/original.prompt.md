# Living Contours

Rolling map lines that bow away from the pointer. Interaction: pointer.

- Ready-made file: [original.html](./original.html) (download it and open it in any browser)
- Preview: ![Living Contours](../../public/thumbs/contour-lines.webp)

Paste the prompt below into ChatGPT, Claude, Gemini or any coding AI. Replace the {{PLACEHOLDERS}} with your own details first.

```text
Build a single, self-contained HTML file (inline CSS and JavaScript, no frameworks, no external assets) for a website hero/section.

Brand: {{BRAND NAME}}
What they offer: {{PRODUCT OR SERVICE}}
Audience: {{TARGET AUDIENCE}}
Colour palette: {{2–4 COLOURS}}
Tone of voice: {{e.g. warm, playful, premium}}

Signature motion — "Living Contours":
Canvas 2D background of about 34 horizontal lines. Each point on a line is offset vertically by a sum of three slow sine waves so the set looks like drifting map contours; lines get more opaque towards the bottom. Near the smoothed pointer the lines bow outward with a Gaussian falloff. Hero copy sits at the bottom over a gradient. One still frame under reduced motion.

Requirements:
- Write real copy for this brand (headline, supporting line, call to action). No lorem ipsum.
- Draw visuals with CSS, SVG or Canvas so the page works with no image files; if photos would help, use clearly marked placeholders.
- Responsive from 360px to wide desktop.
- Honour prefers-reduced-motion with a calm static fallback.
- Keep animation frame-rate independent (time-based, not frame-based).
- Interactive controls must be keyboard accessible and have visible focus states.
```
