# Live Leaderboard

A ranked list where rows glide to their new places when the scores change. Group: Data and feedback.

- Ready-made file: [leaderboard.html](./leaderboard.html)

Replace the {{PLACEHOLDERS}}, then paste this into any coding AI.

```text
Build this UI component as one self-contained HTML file with inline CSS and JavaScript, no frameworks and no external assets.

Component: "Live Leaderboard". A ranked list where rows glide to their new places when the scores change.

How it works:
A leaderboard that reorders with a FLIP animation. Scores live in an array; on each update the script records every row position, sorts, re-appends the rows in the new order, then plays each row from its old position to the new one with a transform transition, so rows glide past each other. A rank badge updates, with gold, silver and bronze colours for the top three, an arrow marks rows that rose or fell, and each score counts to its new value. A button plays a random round; a live region announces the new leader when it changes. Reduced motion swaps the glide for an instant reorder.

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
