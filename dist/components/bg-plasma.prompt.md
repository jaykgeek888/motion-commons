# Plasma Field Background

Classic plasma: overlapping sine waves blend three colours. Group: Heroes and backgrounds.

- Ready-made file: [bg-plasma.html](./bg-plasma.html)

Replace the {{PLACEHOLDERS}}, then paste this into any coding AI.

```text
Build this UI component as one self-contained HTML file with inline CSS and JavaScript, no frameworks and no external assets.

Component: "Plasma Field Background". Classic plasma: overlapping sine waves blend three colours.

How it works:
Classic plasma: overlapping sine waves blend three colours. A full-screen WebGL fragment shader (a single triangle covering the screen) behind hero content. Uniforms: resolution, time, smoothed pointer and three palette colours. Render at about 60% resolution, fall back to a CSS gradient without WebGL, and draw one still frame under reduced motion. Put colours in custom properties at the top, keep it keyboard accessible, and give a calm static version under prefers-reduced-motion.

Make it mine:
- Brand or product: {{BRAND NAME}}
- Colours: {{2–4 COLOURS}}
- Where it goes: {{e.g. the top of my pricing page}}
- Write real labels and copy for this brand. No lorem ipsum.

Requirements:
- Put the colours in CSS custom properties at the top so they are easy to change.
- Responsive from 360px wide to a large desktop.
- Keyboard accessible with visible focus states; use real buttons, links and inputs.
- Honour prefers-reduced-motion with a calm static version.
- Time-based animation (not frame-based), and no layout shift when it starts.
```
