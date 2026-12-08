# Expanding Detail Card

A small card grows into a full panel from where it sat. Group: Cards and galleries.

- Ready-made file: [expand-card.html](./expand-card.html)

Replace the {{PLACEHOLDERS}}, then paste this into any coding AI.

```text
Build this UI component as one self-contained HTML file with inline CSS and JavaScript, no frameworks and no external assets.

Component: "Expanding Detail Card". A small card grows into a full panel from where it sat.

How it works:
A list of compact cards that open into a detail dialog with a shared-element feel. On open, show a native dialog, measure the card and the dialog, and animate the dialog from the card's rectangle to its own (a transform-only FLIP with the Web Animations API) while the backdrop fades in and the body text fades up. Closing plays it in reverse and then calls close(). Escape, the close button and backdrop clicks all close; focus returns to the originating card. Under reduced motion open and close instantly.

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
