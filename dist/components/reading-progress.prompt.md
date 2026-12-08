# Reading Progress Bar and Ring

A bar along the top and a ring around the back-to-top button both fill as you read. Group: Navigation and footers.

- Ready-made file: [reading-progress.html](./reading-progress.html)

Replace the {{PLACEHOLDERS}}, then paste this into any coding AI.

```text
Build this UI component as one self-contained HTML file with inline CSS and JavaScript, no frameworks and no external assets.

Component: "Reading Progress Bar and Ring". A bar along the top and a ring around the back-to-top button both fill as you read.

How it works:
Two reading-progress indicators driven by one calculation. Progress is how far the article has passed the top of the viewport, from 0 to 1. A fixed 3px bar uses scaleX from the left. A round back-to-top button, shown after one viewport of scrolling with a fade and rise, draws an SVG circle whose stroke-dashoffset follows the same value, with the percentage available to screen readers through role="progressbar". The button scrolls to the top smoothly (instantly under reduced motion) and moves focus to the heading.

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
