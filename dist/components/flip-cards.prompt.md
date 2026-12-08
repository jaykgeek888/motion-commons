# Flip Cards

Cards turn over in 3D to show their back. Group: Cards and galleries.

- Ready-made file: [flip-cards.html](./flip-cards.html)

Replace the {{PLACEHOLDERS}}, then paste this into any coding AI.

```text
Build this UI component as one self-contained HTML file with inline CSS and JavaScript, no frameworks and no external assets.

Component: "Flip Cards". Cards turn over in 3D to show their back.

How it works:
Profile cards that flip on click, tap, Enter or Space. Each card is a button with a preserve-3d inner wrapper holding a front (photo, name, role) and a back (short bio) with backface-visibility hidden; the flip uses a slightly springy transition. Hover tilts the card a few degrees as a hint. Track state with aria-pressed and set aria-hidden on whichever face is turned away. Under reduced motion the faces swap without animation.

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
