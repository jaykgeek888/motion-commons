# Activity Log Dashboard

An audit trail with live tail, filters that count, search highlighting and rows that open to show what changed. Group: Dashboards and admin.

- Ready-made file: [dash-activity.html](./dash-activity.html)

Replace the {{PLACEHOLDERS}}, then paste this into any coding AI.

```text
Build this UI component as one self-contained HTML file with inline CSS and JavaScript, no frameworks and no external assets.

Component: "Activity Log Dashboard". An audit trail with live tail, filters that count, search highlighting and rows that open to show what changed.

How it works:
An audit log for an admin. New events slide in at the top while Live is on, and pause into a "new events" button when you scroll down or switch it off. Filter chips show a count for each kind of event and can be combined, the search box highlights matches as you type, and each row opens to show who did it, from where, and the before and after values. A strip above the list plots events for the last 24 hours and narrows the list when a bar is clicked. It sits in a shared admin shell: a dark green sidebar that collapses to icons (and becomes a drawer on small screens), a top bar with search focused by the "/" key, and a light and dark theme remembered between visits. Flat white panels with one-pixel borders on an off-white canvas, one orange accent and one green; the sample content is an invented bike-hire scheme. Everything is drawn with plain HTML, CSS and SVG, with no libraries.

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
