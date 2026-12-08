# Filtering Card Wall

Pick a category and the tiles glide into their new places. Group: Cards and galleries.

- Ready-made file: [filter-wall.html](./filter-wall.html)

Replace the {{PLACEHOLDERS}}, then paste this into any coding AI.

```text
Build this UI component as one self-contained HTML file with inline CSS and JavaScript, no frameworks and no external assets.

Component: "Filtering Card Wall". Pick a category and the tiles glide into their new places.

How it works:
A filterable gallery wall. Tiles of varying spans sit in a dense CSS grid. On filter change, record every visible tile's rectangle, apply the filter (hidden tiles get display none, after a quick scale-and-fade out), then animate each remaining tile from its old position to the new one with a transform-only FLIP via the Web Animations API; newly shown tiles scale in. Filters are toggle buttons with aria-pressed and a count of results is announced. Skip the movement under reduced motion.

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
