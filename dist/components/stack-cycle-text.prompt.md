# Stacking Word Cycle

New words drop onto a serif stack and push the old ones down. Group: Text and numbers.

- Ready-made file: [stack-cycle-text.html](./stack-cycle-text.html)

Replace the {{PLACEHOLDERS}}, then paste this into any coding AI.

```text
Build this UI component as one self-contained HTML file with inline CSS and JavaScript, no frameworks and no external assets.

Component: "Stacking Word Cycle". New words drop onto a serif stack and push the old ones down.

How it works:
A sentence like "We make ___" where the blank is a vertical stack of serif words. Every few seconds a new word drops onto the top in the accent colour, the others move down a row and get smaller and lighter, and the oldest fades out and is removed. Transform and opacity transitions only. Centred on phones. The stack is aria-hidden and a visually hidden sentence lists all the words. Reduced motion shows a static stack.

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
