# Rolling Label Button

Each letter rolls up and a fresh copy rolls in behind it. Group: Buttons and inputs.

- Ready-made file: [roll-label-button.html](./roll-label-button.html)

Replace the {{PLACEHOLDERS}}, then paste this into any coding AI.

```text
Build this UI component as one self-contained HTML file with inline CSS and JavaScript, no frameworks and no external assets.

Component: "Rolling Label Button". Each letter rolls up and a fresh copy rolls in behind it.

How it works:
A pill button whose label is split into letters. Each letter has a copy stacked beneath it; on hover or focus every pair slides up by one line with a 22ms stagger per letter, so the word appears to roll. A round arrow badge does the same sideways: the arrow exits right as a duplicate enters from the left. Put the real label in aria-label and hide the split letters from assistive tech. No movement under reduced motion.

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
