# Undo Toast

Delete something and get a few seconds to take it back, with a ring that counts down. Group: Menus and overlays.

- Ready-made file: [undo-toast.html](./undo-toast.html)

Replace the {{PLACEHOLDERS}}, then paste this into any coding AI.

```text
Build this UI component as one self-contained HTML file with inline CSS and JavaScript, no frameworks and no external assets.

Component: "Undo Toast". Delete something and get a few seconds to take it back, with a ring that counts down.

How it works:
An undo toast for reversible deletes. Clicking remove collapses a list row and raises a toast from the bottom containing the item name, an Undo button and an SVG ring whose stroke drains over five seconds through a CSS animation. Hovering or focusing inside the toast pauses the animation, and its animationend event is what finalises the delete, so the visual and the timer can never disagree. Undo restores the row at its original index with an expand animation. Starting another delete finalises the pending one first. The toast is a role="status" region so it is announced without stealing focus.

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
