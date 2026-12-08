# Star Rating

Five stars that fill as you hover, pop when you choose, and say what each score means. Group: Buttons and inputs.

- Ready-made file: [star-rating.html](./star-rating.html)

Replace the {{PLACEHOLDERS}}, then paste this into any coding AI.

```text
Build this UI component as one self-contained HTML file with inline CSS and JavaScript, no frameworks and no external assets.

Component: "Star Rating". Five stars that fill as you hover, pop when you choose, and say what each score means.

How it works:
A five-star rating built on native radio inputs. Each star is a label wrapping a visually hidden radio and an SVG star; CSS fills every star up to the checked one, and up to the hovered one while the pointer is over the row, using :has() selectors. Choosing a star plays a pop on it and a quick staggered wave on the stars before it. A line of text below gives the meaning of the hovered or chosen score and is announced politely. A clear button resets to no rating. Because these are radios, left and right arrows change the value and the group is one tab stop.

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
