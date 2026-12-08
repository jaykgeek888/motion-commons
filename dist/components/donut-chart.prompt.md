# Donut Chart

A ring chart that draws itself in and highlights a slice when you point at its legend. Group: Data and feedback.

- Ready-made file: [donut-chart.html](./donut-chart.html)

Replace the {{PLACEHOLDERS}}, then paste this into any coding AI.

```text
Build this UI component as one self-contained HTML file with inline CSS and JavaScript, no frameworks and no external assets.

Component: "Donut Chart". A ring chart that draws itself in and highlights a slice when you point at its legend.

How it works:
An SVG donut chart. Each slice is a circle with pathLength 100 whose stroke-dasharray is its percentage and whose rotation is the running total, so no arc maths is needed; slices sweep in with a staggered dash transition. The legend is a list of buttons: hovering, focusing or pressing one thickens its slice, dims the others and swaps the centre label from the total to that slice name, value and percentage. Leaving restores the total. A visually hidden table carries the same data for assistive technology, and colours are chosen to stay distinguishable in greyscale by also varying lightness.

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
