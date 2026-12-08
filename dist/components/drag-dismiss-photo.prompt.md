# Drag Down to Dismiss Photo

A thumbnail grows into a full photo; drag it down and it shrinks back into its place in the grid. Group: Mobile app motion.

- Ready-made file: [drag-dismiss-photo.html](./drag-dismiss-photo.html)

Replace the {{PLACEHOLDERS}}, then paste this into any coding AI.

```text
Build this UI component as one self-contained HTML file with inline CSS and JavaScript, no frameworks and no external assets.

Component: "Drag Down to Dismiss Photo". A thumbnail grows into a full photo; drag it down and it shrinks back into its place in the grid.

How it works:
A phone photo grid of six tiles. Tapping a tile opens a viewer: the photo animates on a spring from the tile position, size and corner radius to a full-width square in the middle of the screen while a black backdrop fades in; the tile itself is hidden while open. Dragging the open photo moves it with the pointer, scales it down by up to 35% with vertical distance and fades the backdrop to 20% over 260px. Releasing after more than 110px of downward travel (or a fast downward flick) springs it back into the tile and closes; otherwise it springs back to full. The caption and close button fade with the backdrop. Escape and the close button also dismiss, and focus returns to the tile.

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
