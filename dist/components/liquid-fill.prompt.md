# Liquid Fill Gauge

A circle fills with rolling liquid to show a percentage. Group: Data and feedback.

- Ready-made file: [liquid-fill.html](./liquid-fill.html)

Replace the {{PLACEHOLDERS}}, then paste this into any coding AI.

```text
Build this UI component as one self-contained HTML file with inline CSS and JavaScript, no frameworks and no external assets.

Component: "Liquid Fill Gauge". A circle fills with rolling liquid to show a percentage.

How it works:
A circular liquid gauge. Inside a clipped circle, two wide SVG wave shapes are translated horizontally in endless loops at different speeds and opacities, and both are translated vertically by the percentage so the surface rises and falls with a slow ease. A centred number counts to the value; it is drawn twice (dark, and white clipped to the liquid) so it stays readable as the level crosses it. Expose the value with role="progressbar" and aria-valuenow. A range input in the demo sets the value; waves hold still under reduced motion.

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
