# Mini Player Expand

Drag the bar at the bottom up into a full player; everything moves with your finger. Group: Mobile app motion.

- Ready-made file: [mini-player-expand.html](./mini-player-expand.html)

Replace the {{PLACEHOLDERS}}, then paste this into any coding AI.

```text
Build this UI component as one self-contained HTML file with inline CSS and JavaScript, no frameworks and no external assets.

Component: "Mini Player Expand". Drag the bar at the bottom up into a full player; everything moves with your finger.

How it works:
A phone music list with a 62px mini player docked at the bottom. One progress value from 0 (mini) to 1 (full) drives the layout: the player sheet top moves from the dock position to 0, the artwork goes from 42px at the left to 226px centred (size, position and corner radius interpolated), the title block moves from beside the thumbnail to below the artwork and grows, the mini controls fade out by 0.3 and the full controls and scrubber fade in from 0.5. Dragging vertically sets the value 1:1; release snaps to the nearer end or follows a fast flick, with a spring. Tapping the mini bar opens it and a chevron button or Escape closes it. Play and pause toggles an equaliser on the artwork and a progress bar that runs and loops.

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
