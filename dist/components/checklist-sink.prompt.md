# Check Off and Sink

Ticking an item strikes it through, then it glides down into the done pile while the rest close up. Group: Mobile app motion.

- Ready-made file: [checklist-sink.html](./checklist-sink.html)

Replace the {{PLACEHOLDERS}}, then paste this into any coding AI.

```text
Build this UI component as one self-contained HTML file with inline CSS and JavaScript, no frameworks and no external assets.

Component: "Check Off and Sink". Ticking an item strikes it through, then it glides down into the done pile while the rest close up.

How it works:
A phone packing list with a To pack section and a Packed section, a count for each and a progress bar. Each row is a button with a round checkbox. Ticking draws the tick with stroke-dashoffset over 250ms and a strike-through line across the label that grows from the left over 300ms. After 380ms the row is moved in the DOM to the top of the Packed section and every row animates from its previous position to its new one over 420ms (measure positions before and after, apply the difference as a transform, then release it). Unticking reverses the tick and line and moves the row to the end of To pack the same way. The counts update on each move, the bar fills to the packed share, and when the To pack section is empty the bar turns green, the heading reads All packed and an empty-state line appears. Rows work with Enter and Space.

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
