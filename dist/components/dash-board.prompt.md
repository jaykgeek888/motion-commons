# Repairs Board

Drag cards between columns; the rest slide out of the way. Group: Dashboards and admin.

- Ready-made file: [dash-board.html](./dash-board.html)

Replace the {{PLACEHOLDERS}}, then paste this into any coding AI.

```text
Build this UI component as one self-contained HTML file with inline CSS and JavaScript, no frameworks and no external assets.

Component: "Repairs Board". Drag cards between columns; the rest slide out of the way.

How it works:
A kanban board: drag a card to another column or to a new place in the same one and the other cards slide out of the way. With a card focused, the left and right arrow keys move it between columns and up and down reorder it. Column counts update and each move is announced to screen readers. Jobs are plain data in JOBS. It sits in a shared admin shell: a dark green sidebar that collapses to icons (and becomes a drawer on small screens), a top bar with search focused by the "/" key, and a light and dark theme remembered between visits. Flat white panels with one-pixel borders on an off-white canvas, one orange accent and one green; the sample content is an invented bike-hire scheme. Charts are drawn as SVG from plain arrays, with no libraries.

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
