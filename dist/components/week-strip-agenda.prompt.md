# Week Strip Agenda

A row of days where the selection glides to the day you pick and the agenda slides in from that side. Group: Mobile app motion.

- Ready-made file: [week-strip-agenda.html](./week-strip-agenda.html)

Replace the {{PLACEHOLDERS}}, then paste this into any coding AI.

```text
Build this UI component as one self-contained HTML file with inline CSS and JavaScript, no frameworks and no external assets.

Component: "Week Strip Agenda". A row of days where the selection glides to the day you pick and the agenda slides in from that side.

How it works:
A phone calendar screen with a seven-day strip (Monday to Sunday) and an agenda list. A rounded highlight sits behind the selected day and travels to a newly chosen day on a spring (stiffness 260, damping 24); the day number above it changes colour as it arrives. The agenda list is replaced on every change and enters from the right when moving forward in time or from the left when moving back (24px slide with fade, rows staggered 40ms). Dragging the strip horizontally moves the day cells with the pointer; releasing past 60px swaps in the next or previous week, entering from the opposite side, and keeps the same weekday selected. Dots under a day show it has events. Left and Right arrows move one day (crossing into the next week at the ends) and a Today button returns to the current date. Events are generated from the date so every day is stable.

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
