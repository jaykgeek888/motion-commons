# Liquid Metal Hero

A WebGL background that moves like slow liquid metal. Interaction: pointer.

- Ready-made file: [original.html](./original.html) (download it and open it in any browser)
- Preview: ![Liquid Metal Hero](../../public/thumbs/mercury-flow.webp)

Paste the prompt below into ChatGPT, Claude, Gemini or any coding AI. Replace the {{PLACEHOLDERS}} with your own details first.

```text
Build a single, self-contained HTML file (inline CSS and JavaScript, no frameworks, no external assets) for a website hero/section.

Brand: {{BRAND NAME}}
What they offer: {{PRODUCT OR SERVICE}}
Audience: {{TARGET AUDIENCE}}
Colour palette: {{2–4 COLOURS}}
Tone of voice: {{e.g. warm, playful, premium}}

Signature motion — "Liquid Metal Hero":
A full-screen WebGL fragment shader behind hero copy. Build a height field from four rounds of domain-warped sine waves, take its slope to fake a surface normal, and use that normal to pick between three metal colours with thin bright bands and a small specular highlight, so it reads as liquid chrome. The smoothed pointer shifts the field slightly. Render at about 60% resolution, fall back to a CSS gradient without WebGL, and draw one still frame under prefers-reduced-motion.

Requirements:
- Write real copy for this brand (headline, supporting line, call to action). No lorem ipsum.
- Draw visuals with CSS, SVG or Canvas so the page works with no image files; if photos would help, use clearly marked placeholders.
- Responsive from 360px to wide desktop.
- Honour prefers-reduced-motion with a calm static fallback.
- Keep animation frame-rate independent (time-based, not frame-based).
- Interactive controls must be keyboard accessible and have visible focus states.
```
