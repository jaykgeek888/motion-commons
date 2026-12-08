# Tilt and Glare Card

The card leans towards your pointer and a glare slides over it. Group: Cards and galleries.

- Ready-made file: [tilt-card.html](./tilt-card.html)

Replace the {{PLACEHOLDERS}}, then paste this into any coding AI.

```text
Build this UI component as one self-contained HTML file with inline CSS and JavaScript, no frameworks and no external assets.

Component: "Tilt and Glare Card". The card leans towards your pointer and a glare slides over it.

How it works:
A card that tilts in 3D with the pointer. Map the pointer position inside the card to rotateX and rotateY of up to 12 degrees, smoothed with exponential damping in a requestAnimationFrame loop that stops when settled. Children use translateZ at different depths for parallax, and a radial-gradient glare layer follows the pointer. On leave, ease back to flat. Disable on touch and under reduced motion.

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
