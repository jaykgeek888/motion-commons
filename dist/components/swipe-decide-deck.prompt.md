# Swipe to Decide Deck

A stack of cards you throw right to keep or left to skip, with stamps that fade in as you drag. Group: Mobile app motion.

- Ready-made file: [swipe-decide-deck.html](./swipe-decide-deck.html)

Replace the {{PLACEHOLDERS}}, then paste this into any coding AI.

```text
Build this UI component as one self-contained HTML file with inline CSS and JavaScript, no frameworks and no external assets.

Component: "Swipe to Decide Deck". A stack of cards you throw right to keep or left to skip, with stamps that fade in as you drag.

How it works:
A phone screen with a stack of recipe cards; three are visible, each lower card 5% smaller and 10px lower. Dragging the top card translates it with the pointer (vertical movement at 30%) and rotates it by 0.06 degrees per pixel. A green Keep stamp (drag right) or grey Skip stamp (drag left) fades in between 20px and 90px of travel. Release past 90px, or with a fast flick, and the card flies 420px off that side over 280ms while the cards below move up one step; otherwise it springs back to centre. Two round buttons under the deck do the same without dragging, as do the Left and Right arrow keys. When the deck is empty a summary lists what was kept with a button to deal again.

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
