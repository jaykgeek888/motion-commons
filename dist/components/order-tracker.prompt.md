# Order Tracker

A row of stages with a line that fills as the order moves along. Group: Data and feedback.

- Ready-made file: [order-tracker.html](./order-tracker.html)

Replace the {{PLACEHOLDERS}}, then paste this into any coding AI.

```text
Build this UI component as one self-contained HTML file with inline CSS and JavaScript, no frameworks and no external assets.

Component: "Order Tracker". A row of stages with a line that fills as the order moves along.

How it works:
An order progress tracker. Stages come from an array and render as an ordered list; a track line sits behind the markers and a fill line scales to the current stage with a transition. Completed markers show a drawn tick, the current marker has a soft pulsing ring and aria-current="step", and upcoming ones are hollow. Each stage shows a label and a time. Buttons advance or reset the demo, and a live region announces the new stage. Below 560px the layout becomes vertical, with the line running down the side and filling by height instead of width.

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
