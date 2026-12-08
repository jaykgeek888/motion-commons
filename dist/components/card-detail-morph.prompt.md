# Card to Detail Morph

Tap a card and it grows into the full screen; Back shrinks it home again. Group: Mobile app motion.

- Ready-made file: [card-detail-morph.html](./card-detail-morph.html)

Replace the {{PLACEHOLDERS}}, then paste this into any coding AI.

```text
Build this UI component as one self-contained HTML file with inline CSS and JavaScript, no frameworks and no external assets.

Component: "Card to Detail Morph". Tap a card and it grows into the full screen; Back shrinks it home again.

How it works:
A phone list of cards. Tapping a card opens a detail view that starts at the exact position and size of the card and animates to cover the screen (top, left, width, height and corner radius, about 480ms, strong ease-out). The picture area animates from the card picture height to a tall hero, and the body copy fades and rises in after 180ms. The source card is hidden while the detail is open. A back button or Escape reverses the animation to the card rectangle, then hides the detail and returns focus to the card. With reduced motion it swaps instantly.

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
