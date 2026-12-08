# Curtain Reveal Lines

Each line is uncovered by a block of colour that sweeps across and off the other side. Group: Text and numbers.

- Ready-made file: [curtain-reveal-text.html](./curtain-reveal-text.html)

Replace the {{PLACEHOLDERS}}, then paste this into any coding AI.

```text
Build this UI component as one self-contained HTML file with inline CSS and JavaScript, no frameworks and no external assets.

Component: "Curtain Reveal Lines". Each line is uncovered by a block of colour that sweeps across and off the other side.

How it works:
A line-by-line curtain reveal. Each line is an inline-block with overflow hidden; a pseudo-element block scales in from the left edge, the text becomes visible at the midpoint while covered, and the block then scales out toward the right, all in one keyframe animation staggered per line through a custom property. Lines alternate between two block colours. An IntersectionObserver starts the sequence the first time the heading is at least half visible, and a button replays it. Text is real and readable throughout by assistive technology; with reduced motion the lines simply appear.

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
