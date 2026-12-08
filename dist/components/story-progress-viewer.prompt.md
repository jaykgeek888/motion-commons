# Story Progress Viewer

Full-screen stories with segmented timers: tap to skip, hold to pause. Group: Mobile app motion.

- Ready-made file: [story-progress-viewer.html](./story-progress-viewer.html)

Replace the {{PLACEHOLDERS}}, then paste this into any coding AI.

```text
Build this UI component as one self-contained HTML file with inline CSS and JavaScript, no frameworks and no external assets.

Component: "Story Progress Viewer". Full-screen stories with segmented timers: tap to skip, hold to pause.

How it works:
A phone screen showing full-bleed story slides with a row of progress segments at the top. A requestAnimationFrame clock fills the current segment over 4 seconds; earlier segments are full, later ones empty. When it completes, the next slide comes in with a short scale and fade and the row loops after the last. A press shorter than 220ms on the right two thirds goes to the next slide, on the left third to the previous. Holding longer pauses the clock and fades the segments and caption out until release. Arrow keys skip and Space toggles pause. With reduced motion the slide change is instant and the timer still runs.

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
