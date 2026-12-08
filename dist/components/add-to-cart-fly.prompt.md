# Fly to Basket

Adding an item throws a copy of it in an arc to the basket, which bumps and counts up. Group: Mobile app motion.

- Ready-made file: [add-to-cart-fly.html](./add-to-cart-fly.html)

Replace the {{PLACEHOLDERS}}, then paste this into any coding AI.

```text
Build this UI component as one self-contained HTML file with inline CSS and JavaScript, no frameworks and no external assets.

Component: "Fly to Basket". Adding an item throws a copy of it in an arc to the basket, which bumps and counts up.

How it works:
A phone shop list with four products, a basket icon in the header and a total bar. Pressing Add clones the product thumbnail and moves it over 620ms along a quadratic curve from the thumbnail to the basket icon (control point 90px above the midpoint) while scaling it to 0.25 and fading it at the end. On arrival the basket icon scales to 1.25 and back, the badge shows the new count, and the bar total counts to the new amount over 350ms. The Add button is replaced by a minus, quantity, plus stepper; plus throws another copy, minus lowers the quantity and at zero the Add button returns. With reduced motion the copy is skipped and numbers change at once.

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
