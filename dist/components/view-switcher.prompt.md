# Grid and List Switcher

A toolbar that flips a collection between a grid and a list, with every item gliding to its new place. Group: Data and feedback.

- Ready-made file: [view-switcher.html](./view-switcher.html)

Replace the {{PLACEHOLDERS}}, then paste this into any coding AI.

```text
Build this UI component as one self-contained HTML file with inline CSS and JavaScript, no frameworks and no external assets.

Component: "Grid and List Switcher". A toolbar that flips a collection between a grid and a list, with every item gliding to its new place.

How it works:
A grid and list view toggle with a FLIP layout animation. Items are one list whose container class switches between a multi-column grid of tall tiles and a single column of rows. On toggle the script records each item rectangle, changes the class, measures again, applies an inverse translate and scale so everything appears unmoved, then transitions the transforms to zero so items glide and resize into place; inner content counter-scales are avoided by animating only position and cross-fading the detail text. The two toggle buttons use aria-pressed, the choice is announced in a live region, and reduced motion switches instantly.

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
