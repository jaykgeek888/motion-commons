# Peeling Stickers

Stickers lift a corner and can be peeled off onto the page. Group: Cards and galleries.

- Ready-made file: [sticker-peel.html](./sticker-peel.html)

Replace the {{PLACEHOLDERS}}, then paste this into any coding AI.

```text
Build this UI component as one self-contained HTML file with inline CSS and JavaScript, no frameworks and no external assets.

Component: "Peeling Stickers". Stickers lift a corner and can be peeled off onto the page.

How it works:
A sheet of die-cut sticker buttons. A registered CSS custom property (--p) animates on hover and focus; it drives a polygon clip-path that cuts the corner off the sticker face, a folded triangle showing the paper backing, and a growing lifted shadow. Clicking clones the sticker to a fixed board, animates it from its spot on the sheet to a random place on the page at a slight angle, and hides the original. A button puts them all back.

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
