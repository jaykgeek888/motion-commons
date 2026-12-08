# Kanban Board

Three columns of task cards you can drag between, or move with the arrow keys. Group: Data and feedback.

- Ready-made file: [kanban-board.html](./kanban-board.html)

Replace the {{PLACEHOLDERS}}, then paste this into any coding AI.

```text
Build this UI component as one self-contained HTML file with inline CSS and JavaScript, no frameworks and no external assets.

Component: "Kanban Board". Three columns of task cards you can drag between, or move with the arrow keys.

How it works:
A kanban board with pointer and keyboard reordering. Cards are focusable list items in three column lists. Pointer drag starts after a 5 pixel threshold with pointer capture: the card lifts with a shadow and slight tilt and follows the pointer by transform, while the script finds the column under the pointer and the card whose midpoint the pointer is above, moves the real element there and re-bases the transform so it stays under the finger. On release it animates to rest. Keyboard: left and right move the focused card to the neighbouring column, up and down reorder within a column, and each move is announced in a live region with the column name and position. Column headers show live counts and an empty column shows a drop hint.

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
