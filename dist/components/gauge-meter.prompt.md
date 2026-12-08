# Gauge Meter

A half-circle dial with a needle that swings to the value and a readout that counts. Group: Data and feedback.

- Ready-made file: [gauge-meter.html](./gauge-meter.html)

Replace the {{PLACEHOLDERS}}, then paste this into any coding AI.

```text
Build this UI component as one self-contained HTML file with inline CSS and JavaScript, no frameworks and no external assets.

Component: "Gauge Meter". A half-circle dial with a needle that swings to the value and a readout that counts.

How it works:
A semicircular gauge drawn in SVG. A track arc and a value arc share one path with pathLength 100, so filling is a single stroke-dasharray change; a needle group rotates from -90 to 90 degrees with a springy transition, and tick marks are generated around the arc. The central number counts toward the new value with requestAnimationFrame, and a zone label (calm, busy, at capacity) changes text and colour at two thresholds. A range input drives it and carries the accessible value text. Under reduced motion the needle and number jump straight to the value.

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
