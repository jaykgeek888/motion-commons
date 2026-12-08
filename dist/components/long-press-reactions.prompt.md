# Long Press Reactions

Hold a message and it lifts out of the chat with a row of reactions and a short menu. Group: Mobile app motion.

- Ready-made file: [long-press-reactions.html](./long-press-reactions.html)

Replace the {{PLACEHOLDERS}}, then paste this into any coding AI.

```text
Build this UI component as one self-contained HTML file with inline CSS and JavaScript, no frameworks and no external assets.

Component: "Long Press Reactions". Hold a message and it lifts out of the chat with a row of reactions and a short menu.

How it works:
A phone chat screen. Pressing a bubble for 420ms (or pressing Enter on it) selects it: the bubble scales to 1.04, the rest of the screen blurs behind a translucent layer, a pill of five reaction buttons scales in above it with each icon popping 35ms after the last, and a menu with Reply, Copy and Delete fades in below. Moving more than 8px before the timer ends cancels the press. Tapping a reaction attaches it as a small badge on the bubble corner (tapping the same one again removes it) and closes the layer. Copy shows a brief "Copied" label; Delete collapses the bubble height to zero and removes it. Tapping the blurred layer or pressing Escape closes everything and returns focus to the bubble.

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
