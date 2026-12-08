# Scratch-off Card

Rub the silver panel away with the pointer or a finger to uncover what is underneath. Group: Cards and galleries.

- Ready-made file: [scratch-card.html](./scratch-card.html)

Replace the {{PLACEHOLDERS}}, then paste this into any coding AI.

```text
Build this UI component as one self-contained HTML file with inline CSS and JavaScript, no frameworks and no external assets.

Component: "Scratch-off Card". Rub the silver panel away with the pointer or a finger to uncover what is underneath.

How it works:
A scratch-off card. The prize is ordinary HTML; a canvas above it is filled with a metallic gradient, speckles and the words "Scratch here", and pointer strokes erase it using destination-out compositing with round line joins. After each stroke the script samples the alpha channel on a coarse grid, and once more than 55 percent is clear it fades the canvas out and announces the prize. The prize text is kept out of the accessibility tree until revealed. A Reveal button gives a non-pointer path and New card redraws the cover with a different prize. The canvas matches the device pixel ratio.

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
