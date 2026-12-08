# Shift Timeline Dashboard

A day planner where shifts are bars you drag along the hours or stretch by their ends. Group: Dashboards and admin.

- Ready-made file: [dash-shifts.html](./dash-shifts.html)

Replace the {{PLACEHOLDERS}}, then paste this into any coding AI.

```text
Build this UI component as one self-contained HTML file with inline CSS and JavaScript, no frameworks and no external assets.

Component: "Shift Timeline Dashboard". A day planner where shifts are bars you drag along the hours or stretch by their ends.

How it works:
A staff rota drawn as a timeline. Each shift is a bar that can be dragged along the day or stretched from either end, snapping to half hours, with its times updating as it moves. Hours per person and cover per hour recalculate live, anyone over eight hours is flagged, and gaps in cover show in a strip underneath. Changing day slides the bars to their new places, and a line marks the current time. It sits in a shared admin shell: a dark green sidebar that collapses to icons (and becomes a drawer on small screens), a top bar with search focused by the "/" key, and a light and dark theme remembered between visits. Flat white panels with one-pixel borders on an off-white canvas, one orange accent and one green; the sample content is an invented bike-hire scheme. Everything is drawn with plain HTML, CSS and SVG, with no libraries.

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
