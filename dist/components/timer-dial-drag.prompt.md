# Drag to Set Timer

Drag a handle around a ring to set the minutes, then watch the arc drain as the timer runs. Group: Mobile app motion.

- Ready-made file: [timer-dial-drag.html](./timer-dial-drag.html)

Replace the {{PLACEHOLDERS}}, then paste this into any coding AI.

```text
Build this UI component as one self-contained HTML file with inline CSS and JavaScript, no frameworks and no external assets.

Component: "Drag to Set Timer". Drag a handle around a ring to set the minutes, then watch the arc drain as the timer runs.

How it works:
A phone timer screen with a ring of 60 tick marks, a coloured arc from 12 o’clock and a round handle at its end. Dragging the handle (or anywhere on the ring) converts the pointer angle to minutes; the change is taken as the shortest angular step from the previous position and added to the value, clamped between 0 and 60, so crossing 12 o’clock cannot jump between empty and full. The value snaps to whole minutes and the centre shows it. Three preset chips (5, 15, 25) animate the arc to that value on a spring. Start begins a countdown: the readout switches to m:ss, and the arc and handle shrink continuously every frame; the button becomes Pause, and a Cancel link restores the set value. At zero the ring pulses three times and reads Done. The ring is a slider: arrow keys change it by one minute, Page keys by five.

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
