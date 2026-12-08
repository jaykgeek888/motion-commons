# Flip Countdown Card

Days, hours, minutes and seconds on flipping panels. Group: Cards and galleries.

- Ready-made file: [countdown-card.html](./countdown-card.html)

Replace the {{PLACEHOLDERS}}, then paste this into any coding AI.

```text
Build this UI component as one self-contained HTML file with inline CSS and JavaScript, no frameworks and no external assets.

Component: "Flip Countdown Card". Days, hours, minutes and seconds on flipping panels.

How it works:
An event card with a live countdown. Four units (days, hours, minutes, seconds) are each drawn as a split-flap panel: static top and bottom halves plus two animated flaps that rotate on the X axis when the value changes, the top flap folding down over 300ms and the bottom flap completing it. Compute the remaining time from Date.now() against a target on each tick so it never drifts, and update a visually hidden live text once a minute for screen readers. Under reduced motion swap numbers without flipping. Show an "It has started" state at zero.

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
