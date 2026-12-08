# Focus Dim Grid

Point at one card and the rest step back. CSS only. Group: Cards and galleries.

- Ready-made file: [focus-grid.html](./focus-grid.html)

Replace the {{PLACEHOLDERS}}, then paste this into any coding AI.

```text
Build this UI component as one self-contained HTML file with inline CSS and JavaScript, no frameworks and no external assets.

Component: "Focus Dim Grid". Point at one card and the rest step back. CSS only.

How it works:
A CSS-only card grid with a focus effect. When any card is hovered or contains keyboard focus, every other card drops to 45% opacity, blurs by 2px and scales to 0.97, while the active card lifts, brightens its border and reveals an arrow. Implement with .grid:has(.card:hover) .card:not(:hover) and the same for :focus-within, so no JavaScript is needed. Transitions are short and reversed smoothly; under reduced motion only the opacity changes.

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
