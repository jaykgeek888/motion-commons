# Lantern Cards

A light follows the pointer across a group of cards. Group: Cards and galleries.

- Ready-made file: [lantern-card.html](./lantern-card.html)

Replace the {{PLACEHOLDERS}}, then paste this into any coding AI.

```text
Build this UI component as one self-contained HTML file with inline CSS and JavaScript, no frameworks and no external assets.

Component: "Lantern Cards". A light follows the pointer across a group of cards.

How it works:
A grid of feature cards where a soft light follows the pointer. Every card gets the pointer position relative to itself as CSS variables, so a radial gradient lights the surface and, through a 1px padding trick, the border; neighbouring cards light their nearest edges too. Fade the light in and out, and show it on the focused card for keyboard users.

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
