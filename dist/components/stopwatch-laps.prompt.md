# Stopwatch with Laps

A stopwatch whose start button reshapes into stop, with laps that slide in and mark the fastest and slowest. Group: Mobile app motion.

- Ready-made file: [stopwatch-laps.html](./stopwatch-laps.html)

Replace the {{PLACEHOLDERS}}, then paste this into any coding AI.

```text
Build this UI component as one self-contained HTML file with inline CSS and JavaScript, no frameworks and no external assets.

Component: "Stopwatch with Laps". A stopwatch whose start button reshapes into stop, with laps that slide in and mark the fastest and slowest.

How it works:
A phone stopwatch. A dial shows a hand that turns once every 60 seconds, updated every frame while running, above a mm:ss.hh readout in tabular figures. The primary button is a pill that reads Start (green) when stopped and Stop (red, slightly narrower) while running, with its width, colour and label transitioning. The secondary button reads Lap while running and Reset when stopped with time on the clock; it is disabled at zero. Lap inserts a row at the top of the list with the lap number and lap time; the row grows from zero height over 300ms so the rows below slide down. When two or more laps exist the fastest is tagged green and the slowest red, recalculated on every lap. Reset clears the hand, the readout and the list. Space toggles start and stop, L records a lap.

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
