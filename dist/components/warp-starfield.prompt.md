# Warp Starfield

Stars stream towards you; hold the button to stretch them. Group: Heroes and backgrounds.

- Ready-made file: [warp-starfield.html](./warp-starfield.html)

Replace the {{PLACEHOLDERS}}, then paste this into any coding AI.

```text
Build this UI component as one self-contained HTML file with inline CSS and JavaScript, no frameworks and no external assets.

Component: "Warp Starfield". Stars stream towards you; hold the button to stretch them.

How it works:
Canvas 2D starfield: about 420 stars with x, y in -1..1 and a depth z that decreases over time; project each with perspective around a vanishing point that eases towards the pointer, and draw a line from last frame's position to this one so faster stars streak. Recycle stars that pass the viewer or leave the screen. A press-and-hold button (pointer, Space or Enter) eases the speed up about tenfold and back. One still frame under reduced motion.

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
