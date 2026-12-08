# Spotlight Button

A soft light follows your pointer across the button and its rim. Group: Buttons and inputs.

- Ready-made file: [spot-glow-button.html](./spot-glow-button.html)

Replace the {{PLACEHOLDERS}}, then paste this into any coding AI.

```text
Build this UI component as one self-contained HTML file with inline CSS and JavaScript, no frameworks and no external assets.

Component: "Spotlight Button". A soft light follows your pointer across the button and its rim.

How it works:
Dark buttons lit by the pointer. A single pointermove listener on the group writes each button its own pointer coordinates as --x and --y. Each button has a radial gradient on its surface and a second, brighter one on a 1px border layer (masked so only the rim shows), both centred on those coordinates, so the rim catches the light even when the pointer is just outside. The glow fades in on entering the group. Keyboard focus centres the light.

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
