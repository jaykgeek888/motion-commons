# Sticky Picture Scroll

Text scrolls past on one side while a pinned picture on the other changes to match. Group: Page sections.

- Ready-made file: [sticky-feature-scroll.html](./sticky-feature-scroll.html)

Replace the {{PLACEHOLDERS}}, then paste this into any coding AI.

```text
Build this UI component as one self-contained HTML file with inline CSS and JavaScript, no frameworks and no external assets.

Component: "Sticky Picture Scroll". Text scrolls past on one side while a pinned picture on the other changes to match.

How it works:
A scroll-driven explainer section. The left column holds four tall text steps; the right column is position:sticky and stacks four CSS-drawn scenes that cross-fade and scale. An IntersectionObserver with a centre-band rootMargin marks the step nearest the middle of the viewport as active, which swaps the scene, dims the other steps and updates a row of dot buttons; pressing a dot scrolls its step to the centre. On narrow screens the picture pins to the top of the viewport above the text instead of beside it. Reduced motion removes the cross-fade and smooth scrolling.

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
