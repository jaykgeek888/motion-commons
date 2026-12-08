# Loading to Done Button

One button that shows working, success or failure. Group: Buttons and inputs.

- Ready-made file: [status-button.html](./status-button.html)

Replace the {{PLACEHOLDERS}}, then paste this into any coding AI.

```text
Build this UI component as one self-contained HTML file with inline CSS and JavaScript, no frameworks and no external assets.

Component: "Loading to Done Button". One button that shows working, success or failure.

How it works:
A submit button with four states: idle, busy, done and failed. On click it sets aria-busy, swaps the label for a spinner without changing width (stack the states in one grid cell), and awaits a promise. On success the background turns green and a tick draws with stroke-dashoffset; on failure it turns red and shakes once. It returns to idle after two seconds. Ignore clicks while busy and announce each state in a polite live region.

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
