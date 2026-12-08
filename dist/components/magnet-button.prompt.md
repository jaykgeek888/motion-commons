# Magnetic Button

Buttons lean towards the pointer; the label leans further. Group: Buttons and inputs.

- Ready-made file: [magnet-button.html](./magnet-button.html)

Replace the {{PLACEHOLDERS}}, then paste this into any coding AI.

```text
Build this UI component as one self-contained HTML file with inline CSS and JavaScript, no frameworks and no external assets.

Component: "Magnetic Button". Buttons lean towards the pointer; the label leans further.

How it works:
Buttons that translate towards the pointer when it comes within about 90px of their edge, by roughly 38% of the distance from their centre, with the label moving an extra third for depth. Smooth with frame-rate-independent exponential damping and spring back when the pointer leaves. Measure from the resting position so the pull does not feed back on itself. Disable on touch devices and under reduced motion.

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
