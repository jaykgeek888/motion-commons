# Delivery Route Tracker

A courier dot travels a drawn route while the arrival time counts down and each stage ticks off. Group: Mobile app motion.

- Ready-made file: [delivery-route-tracker.html](./delivery-route-tracker.html)

Replace the {{PLACEHOLDERS}}, then paste this into any coding AI.

```text
Build this UI component as one self-contained HTML file with inline CSS and JavaScript, no frameworks and no external assets.

Component: "Delivery Route Tracker". A courier dot travels a drawn route while the arrival time counts down and each stage ticks off.

How it works:
A phone order-tracking screen: a stylised map with a curved route from a shop pin to a home pin, and a card with an arrival estimate and four stages (Order packed, Courier on the way, Nearly there, Delivered). One progress value from 0 to 1 drives everything: the courier marker sits at that fraction of the path length (getPointAtLength) and a pulsing ring surrounds it; the travelled part of the route is drawn solid over the dashed remainder using stroke-dashoffset; the estimate reads the remaining minutes of an 18 minute trip; stages complete at 0.05, 0.3, 0.8 and 1 with a tick that scales in. The value advances automatically over 10 seconds and stops at the end. A range input under the stages scrubs it by hand (which pauses the automatic run) and a button replays from the start.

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
