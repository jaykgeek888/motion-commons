# Bottom Sheet

A sheet that rises from the bottom edge and can be dragged between half and full height. Group: Menus and overlays.

- Ready-made file: [bottom-sheet.html](./bottom-sheet.html)

Replace the {{PLACEHOLDERS}}, then paste this into any coding AI.

```text
Build this UI component as one self-contained HTML file with inline CSS and JavaScript, no frameworks and no external assets.

Component: "Bottom Sheet". A sheet that rises from the bottom edge and can be dragged between half and full height.

How it works:
A draggable bottom sheet with two snap points. Opening slides the sheet to half height and fades in a scrim; dragging the header follows the pointer with pointer capture, and on release it snaps to full, half or closed depending on position and fling speed. The handle is a real button that toggles half and full for keyboard users, Esc and a scrim click close, the page behind is inert while open, and focus returns to the opening button. The list inside scrolls independently. Movement uses a single transform so it stays smooth on phones.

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
