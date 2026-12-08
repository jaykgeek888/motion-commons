# Back-to-top Progress Ring

A corner button that appears as you scroll, with a ring that fills as you read. Group: Navigation and footers.

- Ready-made file: [back-to-top-ring.html](./back-to-top-ring.html)

Replace the {{PLACEHOLDERS}}, then paste this into any coding AI.

```text
Build this UI component as one self-contained HTML file with inline CSS and JavaScript, no frameworks and no external assets.

Component: "Back-to-top Progress Ring". A corner button that appears as you scroll, with a ring that fills as you read.

How it works:
A back-to-top button with a progress ring. It is hidden until the page has scrolled 300px, then springs in at the bottom-right. An SVG circle with pathLength 100 has its dash offset set from scroll progress in a requestAnimationFrame-throttled scroll handler, and the percentage is exposed in the button label. Clicking scrolls to the top smoothly (instantly under reduced motion) and moves focus to the page heading so keyboard users are really back at the start. While hidden the button is inert, so it never receives focus off-screen.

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
