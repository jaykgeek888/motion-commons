# Liquid Pull to Refresh

Pull the list down: a drop stretches, snaps and spins while it reloads. Group: Mobile app motion.

- Ready-made file: [tide-pull-refresh.html](./tide-pull-refresh.html)

Replace the {{PLACEHOLDERS}}, then paste this into any coding AI.

```text
Build this UI component as one self-contained HTML file with inline CSS and JavaScript, no frameworks and no external assets.

Component: "Liquid Pull to Refresh". Pull the list down: a drop stretches, snaps and spins while it reloads.

How it works:
A phone screen with a list. Dragging the list down moves it with resistance (half the finger distance, max 130px) and draws an SVG blob in the gap: two circles (top radius shrinking slightly, bottom radius shrinking faster) joined by two cubic curves, so it reads as a drop being stretched. Releasing past 70px starts a refresh: the list settles at 48px, the blob becomes a circle with a rotating arc for about 1.2s, then a new row is inserted at the top with a height and colour flash and the list springs back to 0. Releasing earlier just springs back. A refresh button in the header does the same for keyboard users, and a polite live region announces the update.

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
