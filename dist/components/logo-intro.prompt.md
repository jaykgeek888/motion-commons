# Logo Reveal Intro

The mark draws itself, fills, and the wordmark slides out. Group: Page sections.

- Ready-made file: [logo-intro.html](./logo-intro.html)

Replace the {{PLACEHOLDERS}}, then paste this into any coding AI.

```text
Build this UI component as one self-contained HTML file with inline CSS and JavaScript, no frameworks and no external assets.

Component: "Logo Reveal Intro". The mark draws itself, fills, and the wordmark slides out.

How it works:
A brand intro in four beats using CSS keyframes and delays: the SVG mark outlines draw with stroke-dashoffset (lengths measured in script), each shape fills with its colour as the stroke fades, the mark settles with a small squash, the wordmark letters slide out from behind the mark one by one inside an overflow-clipped box, and a tagline fades in. A Replay button restarts it. The whole lockup has one accessible label. Reduced motion shows the final lockup.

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
