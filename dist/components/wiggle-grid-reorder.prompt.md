# Wiggle Grid Reorder

Hold a tile and the whole grid starts to wiggle; drag it and the others shuffle out of the way. Group: Mobile app motion.

- Ready-made file: [wiggle-grid-reorder.html](./wiggle-grid-reorder.html)

Replace the {{PLACEHOLDERS}}, then paste this into any coding AI.

```text
Build this UI component as one self-contained HTML file with inline CSS and JavaScript, no frameworks and no external assets.

Component: "Wiggle Grid Reorder". Hold a tile and the whole grid starts to wiggle; drag it and the others shuffle out of the way.

How it works:
A phone home screen with a 4-column grid of 16 app tiles laid out by absolute transforms from an order array. Holding a tile for 380ms (or pressing Edit) enters edit mode, where each tile runs a small rotation keyframe with a per-tile negative delay and alternating direction so they look independent. In edit mode, dragging a tile lifts it (scale 1.12, shadow, no wiggle) and moves it with the pointer; the slot under its centre is computed from the grid geometry and, when it changes, the tile is moved to that index in the order array and every other tile transitions (240ms) to its new slot. Releasing drops the tile into its slot. Done or Escape leaves edit mode. With a tile focused in edit mode, the arrow keys move it one slot, announced politely.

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
