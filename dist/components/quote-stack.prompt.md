# Shuffling Quote Stack

A pile of quote cards; the front one swings to the back to show the next. Group: Page sections.

- Ready-made file: [quote-stack.html](./quote-stack.html)

Replace the {{PLACEHOLDERS}}, then paste this into any coding AI.

```text
Build this UI component as one self-contained HTML file with inline CSS and JavaScript, no frameworks and no external assets.

Component: "Shuffling Quote Stack". A pile of quote cards; the front one swings to the back to show the next.

How it works:
A stacked testimonial deck. Cards are absolutely positioned; each card's place in the order sets its scale, vertical offset, rotation and z-index through a custom property, with transitions. Advancing plays a two-stage keyframe on the front card (lift up and out, then drop behind) before the order values update. Next and previous buttons, click on the front card, horizontal swipe (pointer events with a 40px threshold) and arrow keys all work. Only the front card is exposed to assistive tech; the position is announced as "2 of 5". Instant change under reduced motion.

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
