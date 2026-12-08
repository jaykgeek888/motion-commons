# Radar Chart

A six-point spider chart comparing two products, with shapes that open out from the centre. Group: Data and feedback.

- Ready-made file: [radar-chart.html](./radar-chart.html)

Replace the {{PLACEHOLDERS}}, then paste this into any coding AI.

```text
Build this UI component as one self-contained HTML file with inline CSS and JavaScript, no frameworks and no external assets.

Component: "Radar Chart". A six-point spider chart comparing two products, with shapes that open out from the centre.

How it works:
A radar (spider) chart rendered as SVG from a data object. Concentric hexagon grid rings and six labelled axes are generated in script; each series is a polygon with translucent fill plus vertex dots, scaled up from the centre with a staggered spring on load. Legend buttons with aria-pressed toggle a series, fading and shrinking its polygon. Each axis has an invisible focusable hit target; hovering or focusing it highlights the axis and shows a tooltip card with every visible series value. A visually hidden table carries the same data for assistive technology, and the chart scales with its container through the viewBox.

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
