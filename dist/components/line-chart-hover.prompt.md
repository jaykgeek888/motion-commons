# Line Chart with Crosshair

A line that draws itself, then follows your pointer with a marker and a value label. Group: Data and feedback.

- Ready-made file: [line-chart-hover.html](./line-chart-hover.html)

Replace the {{PLACEHOLDERS}}, then paste this into any coding AI.

```text
Build this UI component as one self-contained HTML file with inline CSS and JavaScript, no frameworks and no external assets.

Component: "Line Chart with Crosshair". A line that draws itself, then follows your pointer with a marker and a value label.

How it works:
An SVG line chart computed from an array of values. The script scales the data to a fixed viewBox, builds a smoothed path plus an area fill, draws horizontal grid lines with labels, and animates the line with a stroke-dashoffset transition. Pointer movement finds the nearest data point and moves a vertical guide, a dot and an HTML tooltip to it; the tooltip flips sides near the right edge. The chart is focusable with role="img" and a summary label, and left and right arrows step through points while Home and End jump to the ends, announcing each value in a live region.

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
