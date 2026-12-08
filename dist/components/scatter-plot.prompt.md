# Scatter Plot

A cloud of dots on two axes that pop in, with a legend filter and a label for the dot nearest your pointer. Group: Data and feedback.

- Ready-made file: [scatter-plot.html](./scatter-plot.html)

Replace the {{PLACEHOLDERS}}, then paste this into any coding AI.

```text
Build this UI component as one self-contained HTML file with inline CSS and JavaScript, no frameworks and no external assets.

Component: "Scatter Plot". A cloud of dots on two axes that pop in, with a legend filter and a label for the dot nearest your pointer.

How it works:
An SVG scatter plot generated from data rows with x, y and a category. Axes with tick labels and light grid lines are computed from fixed domains; points are circles coloured by category that scale in with a delay based on x position. Pointer movement finds the nearest point within a radius, enlarges it, draws guide lines to both axes and shows a tooltip with the item name and both values; arrow keys step through points in x order when the plot is focused, so the same readout is available by keyboard. Legend buttons with aria-pressed fade a category out and exclude it from hit testing. The viewBox makes it responsive and a live region mirrors the tooltip.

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
