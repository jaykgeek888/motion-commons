# Counting Stats Band

A row of figures that count up the first time they scroll into view. Group: Page sections.

- Ready-made file: [stats-band.html](./stats-band.html)

Replace the {{PLACEHOLDERS}}, then paste this into any coding AI.

```text
Build this UI component as one self-contained HTML file with inline CSS and JavaScript, no frameworks and no external assets.

Component: "Counting Stats Band". A row of figures that count up the first time they scroll into view.

How it works:
A statistics band. Each figure is written in the HTML with its final value, so it is correct without JavaScript; an IntersectionObserver then counts each from zero to its target once, staggered by 120ms, using an ease-out curve and Intl.NumberFormat for separators, with optional prefix, suffix and decimals from data attributes. A hairline under each stat draws across at the same time. Screen readers get the final value through aria-label while the animated digits are hidden. A replay button reruns it, and reduced motion shows the final numbers immediately.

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
