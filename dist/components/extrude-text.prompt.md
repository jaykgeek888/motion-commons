# Extruded Shadow Type

Chunky letters with a stacked 3D shadow that leans toward wherever the pointer is. Group: Text and numbers.

- Ready-made file: [extrude-text.html](./extrude-text.html)

Replace the {{PLACEHOLDERS}}, then paste this into any coding AI.

```text
Build this UI component as one self-contained HTML file with inline CSS and JavaScript, no frameworks and no external assets.

Component: "Extruded Shadow Type". Chunky letters with a stacked 3D shadow that leans toward wherever the pointer is.

How it works:
A 3D extruded headline made from layered text-shadow. A script builds a shadow list of sixteen offset copies along a direction vector, plus a soft drop shadow at the end, and rewrites it whenever the eased pointer position changes, so the extrusion always points away from the pointer; depth scales with distance up to a limit. The pointer position is smoothed in requestAnimationFrame and the loop stops when it has settled. Touch movement works the same way. Under reduced motion, and before any interaction, a fixed diagonal extrusion is used.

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
