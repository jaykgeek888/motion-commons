# Mercury Flow Hero

A WebGL background that moves like slow liquid metal. Group: Heroes and backgrounds.

- Ready-made file: [mercury-flow.html](./mercury-flow.html)

Replace the {{PLACEHOLDERS}}, then paste this into any coding AI.

```text
Build this UI component as one self-contained HTML file with inline CSS and JavaScript, no frameworks and no external assets.

Component: "Mercury Flow Hero". A WebGL background that moves like slow liquid metal.

How it works:
A full-screen WebGL fragment shader behind hero copy. Build a height field from four rounds of domain-warped sine waves, take its slope to fake a surface normal, and use that normal to pick between three metal colours with thin bright bands and a small specular highlight, so it reads as liquid chrome. The smoothed pointer shifts the field slightly. Render at about 60% resolution, fall back to a CSS gradient without WebGL, and draw one still frame under prefers-reduced-motion.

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
