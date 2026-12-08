# Pinch and Pan Photo

Zoom a photo with two fingers, the wheel or a double tap, and drag it around with elastic edges. Group: Mobile app motion.

- Ready-made file: [pinch-zoom-photo.html](./pinch-zoom-photo.html)

Replace the {{PLACEHOLDERS}}, then paste this into any coding AI.

```text
Build this UI component as one self-contained HTML file with inline CSS and JavaScript, no frameworks and no external assets.

Component: "Pinch and Pan Photo". Zoom a photo with two fingers, the wheel or a double tap, and drag it around with elastic edges.

How it works:
A phone photo viewer. The picture has a scale (1 to 4) and an x, y offset applied as one transform. Two pointers: scale is multiplied by the ratio of the current to the starting finger distance and the offset is adjusted so the midpoint stays fixed, plus the midpoint movement. One pointer when zoomed: pan. The wheel zooms around the cursor. A double tap or double click toggles between 1 and 2.5 around the tapped point. While dragging, offsets beyond the allowed range (half of the scaled size minus the viewport) move at 0.35x, and scale below 1 or above 4 is allowed at reduced rate; on release a spring returns scale and offset to the nearest valid values. A read-out shows the zoom percentage, and plus, minus and 0 keys or the on-screen buttons zoom from the keyboard, with arrow keys panning.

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
