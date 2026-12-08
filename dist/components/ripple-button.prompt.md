# Ink Ripple Button

A circle of ink spreads from exactly where you press. Group: Buttons and inputs.

- Ready-made file: [ripple-button.html](./ripple-button.html)

Replace the {{PLACEHOLDERS}}, then paste this into any coding AI.

```text
Build this UI component as one self-contained HTML file with inline CSS and JavaScript, no frameworks and no external assets.

Component: "Ink Ripple Button". A circle of ink spreads from exactly where you press.

How it works:
Buttons that show an ink ripple on press. On pointerdown, add a span inside the button centred on the pointer; make its diameter twice the distance to the furthest corner so it always covers the whole button, animate it from scale 0 to 1 while fading out over about 600ms, then remove it. Use currentColor at low opacity so it works on filled, soft and outlined variants. Enter and Space ripple from the centre. No ripple under reduced motion.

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
