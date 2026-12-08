# Swipe-to-decide Cards

A stack of cards you drag left to skip or right to keep, with buttons that do the same. Group: Cards and galleries.

- Ready-made file: [swipe-decide-cards.html](./swipe-decide-cards.html)

Replace the {{PLACEHOLDERS}}, then paste this into any coding AI.

```text
Build this UI component as one self-contained HTML file with inline CSS and JavaScript, no frameworks and no external assets.

Component: "Swipe-to-decide Cards". A stack of cards you drag left to skip or right to keep, with buttons that do the same.

How it works:
A swipeable decision deck. Cards are stacked with the next two peeking behind at reduced scale. Dragging the top card with pointer capture translates and rotates it and fades in a Keep or Skip stamp according to direction; releasing beyond a distance or speed threshold flings it off-screen and promotes the cards beneath with a spring, otherwise it snaps back. Skip and Keep buttons, and the left and right arrow keys, trigger the same exits. A live region reports each decision and a summary with a restart button appears when the stack is empty. Vertical page scrolling still works on touch because only horizontal movement is captured.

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
