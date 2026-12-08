# Funnel Chart

Stacked bars that narrow stage by stage, showing how many people continue and how many drop away. Group: Data and feedback.

- Ready-made file: [funnel-chart.html](./funnel-chart.html)

Replace the {{PLACEHOLDERS}}, then paste this into any coding AI.

```text
Build this UI component as one self-contained HTML file with inline CSS and JavaScript, no frameworks and no external assets.

Component: "Funnel Chart". Stacked bars that narrow stage by stage, showing how many people continue and how many drop away.

How it works:
A conversion funnel built from an array of stage counts. Each stage is a list item with a centred bar whose width is its share of the first stage, growing from the middle with a staggered scale transition on load, and a label with the count formatted by Intl.NumberFormat. Between stages a small connector shows the step conversion percentage. Stages are focusable; hover or focus highlights the bar and updates a detail line with the count, share of the top and number lost since the previous stage. The script also finds the step with the largest proportional drop and marks it in a summary sentence. Bars have a minimum width so small values stay legible.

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
