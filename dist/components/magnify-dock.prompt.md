# Magnify Dock

Icon buttons swell as the pointer passes over the bar. Group: Navigation and footers.

- Ready-made file: [magnify-dock.html](./magnify-dock.html)

Replace the {{PLACEHOLDERS}}, then paste this into any coding AI.

```text
Build this UI component as one self-contained HTML file with inline CSS and JavaScript, no frameworks and no external assets.

Component: "Magnify Dock". Icon buttons swell as the pointer passes over the bar.

How it works:
A frosted bar of icon buttons anchored to the bottom. Each icon size depends on its horizontal distance from the pointer through a smooth bell curve (resting 54px, peak 92px, reach 150px) and eases with exponential damping; icons grow upward from a fixed baseline. Show the name in a tooltip on hover and focus, and hop on click. Keep a fixed size on touch and under reduced motion.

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
