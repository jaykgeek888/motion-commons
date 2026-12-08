# Swipe Row Actions

Drag a message left for Archive and Delete; a long swipe deletes, with undo. Group: Mobile app motion.

- Ready-made file: [swipe-row-actions.html](./swipe-row-actions.html)

Replace the {{PLACEHOLDERS}}, then paste this into any coding AI.

```text
Build this UI component as one self-contained HTML file with inline CSS and JavaScript, no frameworks and no external assets.

Component: "Swipe Row Actions". Drag a message left for Archive and Delete; a long swipe deletes, with undo.

How it works:
A phone inbox list. Each row has an action layer underneath (Archive, Delete) and a face on top that follows horizontal drags. Up to 132px the face tracks the finger 1:1 and the action icons scale from 0.6 to 1 with progress; beyond that it moves at 0.5x. When the raw drag passes 210px the Delete action expands to fill the row; releasing there deletes. Releasing past 60px leaves the row open at 132px, otherwise it closes. Only one row is open at a time. Removing a row slides the face away, then animates the row height to 0, and shows a toast with Undo that puts the row back in its old position. The action buttons are real buttons: focusing one opens its row.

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
