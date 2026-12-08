# Swipe Up to Unlock

The lock screen lifts away under your finger while the home screen icons zoom in from behind it. Group: Mobile app motion.

- Ready-made file: [lock-swipe-up.html](./lock-swipe-up.html)

Replace the {{PLACEHOLDERS}}, then paste this into any coding AI.

```text
Build this UI component as one self-contained HTML file with inline CSS and JavaScript, no frameworks and no external assets.

Component: "Swipe Up to Unlock". The lock screen lifts away under your finger while the home screen icons zoom in from behind it.

How it works:
A phone lock screen with a large clock, the date, one notification and a bar at the bottom, over a home screen with a grid of twelve app icons. A progress value from 0 (locked) to 1 (open) is set by dragging up: progress is the upward distance divided by 60% of the screen height. The lock layer translates up by progress times the screen height and fades out over the second half; the clock scales to 0.85. Home icons scale from 1.5 to 1 and fade in, each delayed slightly by its distance from the centre, and the wallpaper brightens. Release above 0.33 progress, or with an upward flick faster than 0.5px per ms, springs to 1 (stiffness 180, damping 22); otherwise it springs to 0. The date under the clock is today’s. A Lock button on the home screen springs back to 0. The bottom bar is a button, so Enter or Space unlocks; the hidden layer is inert.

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
