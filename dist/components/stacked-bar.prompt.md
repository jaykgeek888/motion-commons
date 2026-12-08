# Segmented Usage Bar

One bar split into coloured segments that resize when you switch the period. Group: Data and feedback.

- Ready-made file: [stacked-bar.html](./stacked-bar.html)

Replace the {{PLACEHOLDERS}}, then paste this into any coding AI.

```text
Build this UI component as one self-contained HTML file with inline CSS and JavaScript, no frameworks and no external assets.

Component: "Segmented Usage Bar". One bar split into coloured segments that resize when you switch the period.

How it works:
A segmented horizontal bar for part-to-whole data. Each segment is a flex item whose flex-grow is its value, so switching between two datasets animates every boundary at once through a flex transition, and the bar grows from zero on load. Segments have small gaps and rounded outer corners. The legend lists each category with its value and share; hovering or focusing a legend button or a segment highlights the pair and dims the others. A header shows used and remaining amounts that count to the new totals, and a segmented control picks the period.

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
