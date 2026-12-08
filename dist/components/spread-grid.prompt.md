# Scroll Spread Gallery

A pile of photos deals itself out into a grid as you scroll. Group: Cards and galleries.

- Ready-made file: [spread-grid.html](./spread-grid.html)

Replace the {{PLACEHOLDERS}}, then paste this into any coding AI.

```text
Build this UI component as one self-contained HTML file with inline CSS and JavaScript, no frameworks and no external assets.

Component: "Scroll Spread Gallery". A pile of photos deals itself out into a grid as you scroll.

How it works:
A tall scroll track with a sticky, full-height stage holding an ordinary CSS grid of photos. The script measures each cell and stores its offset to the grid centre and a random tilt. Scroll progress through the track moves each photo from the pile (offset, tilted, slightly larger) to its cell with an ease-out, one after another. Two columns of squares on phones. Reduced motion shows the finished grid.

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
