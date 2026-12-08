# Product Tour Spotlight

A guided tour that dims the page and moves a spotlight from one control to the next. Group: Menus and overlays.

- Ready-made file: [tour-spotlight.html](./tour-spotlight.html)

Replace the {{PLACEHOLDERS}}, then paste this into any coding AI.

```text
Build this UI component as one self-contained HTML file with inline CSS and JavaScript, no frameworks and no external assets.

Component: "Product Tour Spotlight". A guided tour that dims the page and moves a spotlight from one control to the next.

How it works:
A product tour. Steps are an array of selector, title and text. Starting the tour shows a fixed highlight box whose enormous box-shadow dims everything else; moving to a step transitions its position and size to the target bounding box, so the cut-out glides and reshapes. A tip card positions itself below the target, or above when there is no room, clamped to the viewport, with a step counter, dots, Back, Next and a close button. Left and right arrows move, Esc ends, focus goes to the Next button on each step and returns to the start button at the end. The tour re-measures on resize and scroll.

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
