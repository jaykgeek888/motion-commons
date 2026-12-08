# Morphing Blob Hero

A soft shape behind the headline slowly changes outline and colour. Group: Heroes and backgrounds.

- Ready-made file: [morph-blob-hero.html](./morph-blob-hero.html)

Replace the {{PLACEHOLDERS}}, then paste this into any coding AI.

```text
Build this UI component as one self-contained HTML file with inline CSS and JavaScript, no frameworks and no external assets.

Component: "Morphing Blob Hero". A soft shape behind the headline slowly changes outline and colour.

How it works:
A hero with a single animated blob drawn as an SVG path. Place eight control points evenly around a circle; each point's radius oscillates with its own sine phase and speed. Every frame, compute the points and join them into a closed smooth path using midpoint quadratic curves, then set the path's d attribute. Fill with a two-stop gradient whose angle rotates slowly, and offset the whole shape a little towards the smoothed pointer. A second, fainter copy rotated 180 degrees adds depth. Time-based, paused when hidden, still under reduced motion.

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
