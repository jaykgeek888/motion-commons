# Blur-up Image Reveal

A soft colour preview sharpens into the picture as it arrives. Group: Data and feedback.

- Ready-made file: [blur-up-reveal.html](./blur-up-reveal.html)

Replace the {{PLACEHOLDERS}}, then paste this into any coding AI.

```text
Build this UI component as one self-contained HTML file with inline CSS and JavaScript, no frameworks and no external assets.

Component: "Blur-up Image Reveal". A soft colour preview sharpens into the picture as it arrives.

How it works:
A progressive image-loading pattern. Each figure reserves its space with aspect-ratio and shows a low-detail placeholder (a blurred gradient standing in for a tiny thumbnail). When the frame nears the viewport (IntersectionObserver with a 200px margin), start loading the full image; on load, cross-fade it in over 700ms while the placeholder's blur and 1.06 scale ease to none. In the demo, full images are generated SVG data URLs with an artificial per-item delay, and a "Reload" button replays it. Use real img elements with alt text, width and height, and skip the fade under reduced motion.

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
