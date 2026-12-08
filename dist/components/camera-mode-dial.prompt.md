# Camera Mode Dial

A strip of camera modes that slides under a fixed marker, with a shutter that changes shape for each mode. Group: Mobile app motion.

- Ready-made file: [camera-mode-dial.html](./camera-mode-dial.html)

Replace the {{PLACEHOLDERS}}, then paste this into any coding AI.

```text
Build this UI component as one self-contained HTML file with inline CSS and JavaScript, no frameworks and no external assets.

Component: "Camera Mode Dial". A strip of camera modes that slides under a fixed marker, with a shutter that changes shape for each mode.

How it works:
A phone camera screen: a viewfinder scene, a horizontal strip of five mode labels (Time-lapse, Video, Photo, Portrait, Pano) and a round shutter button. The strip drags horizontally 1:1 with the pointer and on release springs so the nearest label is centred under a small marker; that label turns accent-coloured. Tapping a label or pressing Left and Right also moves it. The shutter is a ring with an inner shape: white disc in photo modes, red disc in Video and Time-lapse. In photo modes pressing it shrinks the disc briefly and flashes a white layer over the viewfinder, and a counter of shots increases. In video modes pressing it morphs the disc into a small rounded square, shows a blinking dot with a running m:ss timer at the top, and pressing again stops. Portrait adds a soft vignette to the viewfinder; Pano adds a guide line. Changing mode stops any recording.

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
