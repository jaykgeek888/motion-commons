# Edge Swipe Back

Drag the screen from its left edge to peel it away and uncover the one underneath. Group: Mobile app motion.

- Ready-made file: [edge-swipe-back.html](./edge-swipe-back.html)

Replace the {{PLACEHOLDERS}}, then paste this into any coding AI.

```text
Build this UI component as one self-contained HTML file with inline CSS and JavaScript, no frameworks and no external assets.

Component: "Edge Swipe Back". Drag the screen from its left edge to peel it away and uncover the one underneath.

How it works:
A phone with two stacked screens: a list underneath and a detail on top. A single value from 0 (detail showing) to 1 (list showing) drives both: the detail is translated by value times the screen width and carries a soft shadow on its left edge; the list is translated from minus 28 percent to 0 and a dark scrim over it fades from 0.35 to 0. A drag that starts within 34px of the left edge of the detail sets the value from the horizontal distance. On release it springs to 1 if the value is past 0.45 or the flick is faster than 0.45px per ms, otherwise back to 0. The header back button runs the same motion, choosing a list row pushes the detail back in from the right, and Escape or the left arrow goes back. The hidden screen is inert.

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
