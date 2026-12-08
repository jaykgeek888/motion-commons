# Support Inbox

Conversation list, reading pane, reply, snooze and done. Group: Dashboards and admin.

- Ready-made file: [dash-inbox.html](./dash-inbox.html)

Replace the {{PLACEHOLDERS}}, then paste this into any coding AI.

```text
Build this UI component as one self-contained HTML file with inline CSS and JavaScript, no frameworks and no external assets.

Component: "Support Inbox". Conversation list, reading pane, reply, snooze and done.

How it works:
A two-pane inbox: a list of conversations with Open, Snoozed and Done tabs, and a reading pane that slides in for the chosen one. Reply adds your message to the thread, Done and Snooze move it to another tab, and unread dots clear when a conversation is opened. On narrow screens the list and the reading pane take turns. It sits in a shared admin shell: a dark green sidebar that collapses to icons (and becomes a drawer on small screens), a top bar with search focused by the "/" key, and a light and dark theme remembered between visits. Flat white panels with one-pixel borders on an off-white canvas, one orange accent and one green; the sample content is an invented bike-hire scheme. Charts are drawn as SVG from plain arrays, with no libraries.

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
