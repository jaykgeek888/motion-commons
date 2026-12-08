# Live Status Pill

A pill at the top of the screen that grows to show a timer, a ride or a track. Group: Mobile app motion.

- Ready-made file: [live-status-pill.html](./live-status-pill.html)

Replace the {{PLACEHOLDERS}}, then paste this into any coding AI.

```text
Build this UI component as one self-contained HTML file with inline CSS and JavaScript, no frameworks and no external assets.

Component: "Live Status Pill". A pill at the top of the screen that grows to show a timer, a ride or a track.

How it works:
A phone home screen with a dark pill centred near the top and three buttons that start an activity (timer, ride, music). The pill has four sizes: idle 84x26, compact 190x34, expanded 262x150, each with its own corner radius, and it transitions between them with an overshooting curve (about 520ms). Content for each size crossfades: compact shows an icon and one live value (a running stopwatch, minutes to arrival, an animated equaliser); expanded shows a title, a detail line, a progress bar and an End button. Tapping the pill toggles compact and expanded; Escape or a tap outside collapses it; End returns to idle. The pill is a button with aria-expanded and the live value is announced politely only when the activity changes.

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
