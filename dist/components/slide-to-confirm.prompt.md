# Slide to Confirm

A payment button you slide instead of tap: the track fills, the label fades, and the handle becomes a tick. Group: Mobile app motion.

- Ready-made file: [slide-to-confirm.html](./slide-to-confirm.html)

Replace the {{PLACEHOLDERS}}, then paste this into any coding AI.

```text
Build this UI component as one self-contained HTML file with inline CSS and JavaScript, no frameworks and no external assets.

Component: "Slide to Confirm". A payment button you slide instead of tap: the track fills, the label fades, and the handle becomes a tick.

How it works:
A phone payment summary with a slide-to-confirm track at the bottom. The round handle drags horizontally inside the track, clamped to its width. A fill grows behind the handle and the label "Slide to send" fades out over the first 60% of travel. Releasing below 92% springs the handle back to the start (stiffness 260, damping 22). Reaching 92% locks it at the end: the arrow icon swaps for a tick, the track turns green, the amount heading changes to a sent state and a "Send another" button resets everything. The handle is a focusable slider: Right arrow moves it a quarter each press, Left moves it back, End or Enter confirms.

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
