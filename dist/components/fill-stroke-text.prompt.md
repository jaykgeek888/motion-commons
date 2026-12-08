# Outline to Fill Text

Outlined words fill with colour as you scroll, or when you hover them. Group: Text and numbers.

- Ready-made file: [fill-stroke-text.html](./fill-stroke-text.html)

Replace the {{PLACEHOLDERS}}, then paste this into any coding AI.

```text
Build this UI component as one self-contained HTML file with inline CSS and JavaScript, no frameworks and no external assets.

Component: "Outline to Fill Text". Outlined words fill with colour as you scroll, or when you hover them.

How it works:
A scroll-linked text fill. Each line is drawn twice in the same place: an outlined version (transparent fill, text-stroke) and a solid version clipped with clip-path inset from the right by a custom property. On scroll, compute for each line how far it has travelled from the bottom 85% of the viewport to the 35% mark and set that as its fill progress; lines therefore fill one after another as you read down. Hover or focus sets the fill to 100% with a transition. The solid copy is aria-hidden so text is read once. Under reduced motion all lines are simply solid.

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
