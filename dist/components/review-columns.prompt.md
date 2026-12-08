# Drifting Review Columns

Three columns of short reviews drift up and down past each other. Group: Page sections.

- Ready-made file: [review-columns.html](./review-columns.html)

Replace the {{PLACEHOLDERS}}, then paste this into any coding AI.

```text
Build this UI component as one self-contained HTML file with inline CSS and JavaScript, no frameworks and no external assets.

Component: "Drifting Review Columns". Three columns of short reviews drift up and down past each other.

How it works:
A wall of testimonials in three columns. Each column holds its cards twice and translates by exactly half its height in a linear infinite loop, so it never jumps; the middle column runs in reverse and each has a different duration. The duplicate set is aria-hidden and inert. A mask fades the top and bottom edges. Hovering or focusing within the wall eases the animation to a stop using the Web Animations API playbackRate, then back to full speed. Collapses to one column on phones. Under reduced motion the columns are static and the wall scrolls normally.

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
