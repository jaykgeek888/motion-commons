# Swinging Letters

Letters hang from pins and swing when you sweep past. Group: Text and numbers.

- Ready-made file: [swing-letters.html](./swing-letters.html)

Replace the {{PLACEHOLDERS}}, then paste this into any coding AI.

```text
Build this UI component as one self-contained HTML file with inline CSS and JavaScript, no frameworks and no external assets.

Component: "Swinging Letters". Letters hang from pins and swing when you sweep past.

How it works:
A big heading whose letters each hang from a pin on a rail, with the rotation origin above the letter. Moving the pointer through a letter adds angular velocity proportional to the pointer speed; a damped spring brings each letter back to hanging straight. The animation loop only runs while something is moving. Keyboard focus on the heading, or a Shake button, nudges all letters in alternating directions. The heading keeps its text in aria-label. Reduced motion disables the swing.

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
