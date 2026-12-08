# Activity Heat Calendar

A grid of days shaded by how much happened, with a tooltip and arrow-key travel. Group: Data and feedback.

- Ready-made file: [heat-calendar.html](./heat-calendar.html)

Replace the {{PLACEHOLDERS}}, then paste this into any coding AI.

```text
Build this UI component as one self-contained HTML file with inline CSS and JavaScript, no frameworks and no external assets.

Component: "Activity Heat Calendar". A grid of days shaded by how much happened, with a tooltip and arrow-key travel.

How it works:
A contribution-style heat calendar. Twenty weeks by seven days of cells are generated from an array of counts, each mapped to one of five shades of a single hue, with month labels above and weekday labels at the side. Columns fade and rise in sequence on load. The grid is one tab stop using roving tabindex: arrow keys move a day or a week, Home and End jump to the ends, and the focused or hovered cell shows a tooltip with the date and count, also exposed through aria-label. A legend explains the scale and a total sits above. The grid scrolls sideways inside its card on small screens.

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
