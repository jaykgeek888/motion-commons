# Map Sheet with Three Stops

A sheet over a map that rests at peek, half and full height and pulls the map along with it. Group: Mobile app motion.

- Ready-made file: [map-sheet-detents.html](./map-sheet-detents.html)

Replace the {{PLACEHOLDERS}}, then paste this into any coding AI.

```text
Build this UI component as one self-contained HTML file with inline CSS and JavaScript, no frameworks and no external assets.

Component: "Map Sheet with Three Stops". A sheet over a map that rests at peek, half and full height and pulls the map along with it.

How it works:
A phone screen with a stylised map and a bottom sheet for one place. The sheet has three resting positions: peek (title only), half (title plus opening hours) and full (everything, map dimmed). Dragging the sheet header moves it 1:1 with the pointer; beyond the top or bottom stop it moves at a third of the speed (rubber band). On release it picks the stop nearest to the current position plus 0.18s of the release velocity and travels there on a spring (stiffness 210, damping 26). A progress value from 0 (peek) to 1 (full) drives the rest: the map shifts up 70px and scales to 1.06, a dark layer fades in over the top half of the travel, and the lower sections of the sheet fade in. The grip is a focusable slider: Up and Down arrows move one stop, Home and End jump to the ends.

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
