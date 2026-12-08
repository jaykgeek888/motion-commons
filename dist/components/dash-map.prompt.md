# Fleet Map Dashboard

A city map of docks you can pan and zoom, with fill rings, a ranked list and vans you can send. Group: Dashboards and admin.

- Ready-made file: [dash-map.html](./dash-map.html)

Replace the {{PLACEHOLDERS}}, then paste this into any coding AI.

```text
Build this UI component as one self-contained HTML file with inline CSS and JavaScript, no frameworks and no external assets.

Component: "Fleet Map Dashboard". A city map of docks you can pan and zoom, with fill rings, a ranked list and vans you can send.

How it works:
A live operations map: every dock is a pin whose ring shows how full it is, empty and full docks pulse, and the map pans by dragging and zooms with buttons or the wheel. A list beside it ranks the docks that need attention; choosing one flies the map to it and opens a card with bikes, spaces and a Send van button. Sending a van draws its route, drives it there and levels the dock, with the figures counting to their new values. It sits in a shared admin shell: a dark green sidebar that collapses to icons (and becomes a drawer on small screens), a top bar with search focused by the "/" key, and a light and dark theme remembered between visits. Flat white panels with one-pixel borders on an off-white canvas, one orange accent and one green; the sample content is an invented bike-hire scheme. Everything is drawn with plain HTML, CSS and SVG, with no libraries.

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
