# Switch Styles

Six on-off switches with different characters: springy, squishy, labelled, icon, day and night, and a lock. Group: Buttons and inputs.

- Ready-made file: [switch-set.html](./switch-set.html)

Replace the {{PLACEHOLDERS}}, then paste this into any coding AI.

```text
Build this UI component as one self-contained HTML file with inline CSS and JavaScript, no frameworks and no external assets.

Component: "Switch Styles". Six on-off switches with different characters: springy, squishy, labelled, icon, day and night, and a lock.

How it works:
A set of six switch controls. Every switch is a button with role="switch" and aria-checked, a visible text label and a 52 by 30 pixel track; state styling keys off aria-checked so no extra classes are needed. Variants: a spring thumb that overshoots, a thumb that stretches wider while pressed and in transit, a track with On and Off text that slides, a thumb containing a tick that draws in, a day and night track where a sun becomes a moon and stars fade in, and a lock whose shackle lifts. Motion is transform, width and opacity only. One delegated click handler flips aria-checked, and reduced motion removes the transitions.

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
