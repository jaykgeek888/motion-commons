# Reading Progress Ring

A small ring in the corner fills as you scroll and becomes a back-to-top button. Group: Scroll reveals.

- Ready-made file: [scroll-progress-ring.html](./scroll-progress-ring.html)

Replace the {{PLACEHOLDERS}}, then paste this into any coding AI.

```text
Build this UI component as one self-contained HTML file with inline CSS and JavaScript, no frameworks and no external assets.

Component: "Reading Progress Ring". A small ring in the corner fills as you scroll and becomes a back-to-top button.

How it works:
A scroll-linked effect: a small ring in the corner fills as you scroll and becomes a back-to-top button. A scroll listener (throttled with requestAnimationFrame) writes a 0 to 1 progress value into a CSS custom property, and the CSS reads it, so no animation library is needed. Under reduced motion the end state shows straight away. Put colours in custom properties at the top, keep it keyboard accessible, and give a calm static version under prefers-reduced-motion.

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
