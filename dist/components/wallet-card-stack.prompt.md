# Wallet Card Stack

Overlapping cards where the one you tap rises to the top and the rest drop into a pile at the bottom. Group: Mobile app motion.

- Ready-made file: [wallet-card-stack.html](./wallet-card-stack.html)

Replace the {{PLACEHOLDERS}}, then paste this into any coding AI.

```text
Build this UI component as one self-contained HTML file with inline CSS and JavaScript, no frameworks and no external assets.

Component: "Wallet Card Stack". Overlapping cards where the one you tap rises to the top and the rest drop into a pile at the bottom.

How it works:
A phone wallet with four overlapping payment cards, each offset 58px below the last. Tapping a card selects it: it moves to the top position, the other cards move to a pile near the bottom of the screen with only 12px of each showing, staggered 40ms apart, all on a 480ms spring-like curve. A panel with the selected card’s three latest payments fades and rises in below it. Tapping the selected card or anywhere on the pile returns every card to its stacked position and hides the panel. Cards are buttons with their state exposed through aria-expanded; Escape closes. Positions are set with translateY only, from the stack order, so no layout work happens during the move.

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
