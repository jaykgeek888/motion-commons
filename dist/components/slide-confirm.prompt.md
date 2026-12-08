# Slide to Confirm

Drag the handle to the end to confirm; let go early and it springs back. Group: Buttons and inputs.

- Ready-made file: [slide-confirm.html](./slide-confirm.html)

Replace the {{PLACEHOLDERS}}, then paste this into any coding AI.

```text
Build this UI component as one self-contained HTML file with inline CSS and JavaScript, no frameworks and no external assets.

Component: "Slide to Confirm". Drag the handle to the end to confirm; let go early and it springs back.

How it works:
A slide-to-confirm control for actions that should not happen by accident. The handle is a button with role="slider" that drags horizontally with pointer capture; a fill follows it and the track label fades with distance. Releasing past 92% snaps to the end, shows a tick and fires a "confirm" event; releasing earlier springs back. Keyboard: Right and Left move 10%, End or Enter completes, Home resets. A reset link restores it. Touch-action is set so vertical page scrolling still works.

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
