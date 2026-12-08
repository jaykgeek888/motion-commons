# Stacked Card Modals

A sheet rises over the screen while the screen behind shrinks back; a second sheet stacks on the first. Group: Mobile app motion.

- Ready-made file: [stacked-card-modal.html](./stacked-card-modal.html)

Replace the {{PLACEHOLDERS}}, then paste this into any coding AI.

```text
Build this UI component as one self-contained HTML file with inline CSS and JavaScript, no frameworks and no external assets.

Component: "Stacked Card Modals". A sheet rises over the screen while the screen behind shrinks back; a second sheet stacks on the first.

How it works:
A phone trips list with a New trip button. Each of two modal cards has a progress value from 0 (off-screen below) to 1 (open). The card’s vertical position is (1 minus progress) of its height. The base screen scales to 0.92 and moves down 10px as the first card opens, and to 0.88 as the second opens, with corner radius and a dark overlay following the same values; the first card scales to 0.95 and lifts 10px as the second opens over it. Buttons drive the values with a spring (stiffness 220, damping 26). Dragging a card header down sets that card’s progress directly from the drag distance, so everything behind responds live; release below 0.6 progress, or with a fast downward flick, closes it, otherwise it springs back open. Layers behind the top card are inert, Escape closes the top card and focus returns to the button that opened it.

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
