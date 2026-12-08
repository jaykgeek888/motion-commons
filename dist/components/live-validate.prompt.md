# Live Validating Fields

Fields check themselves as you leave them and say exactly what is wrong. Group: Buttons and inputs.

- Ready-made file: [live-validate.html](./live-validate.html)

Replace the {{PLACEHOLDERS}}, then paste this into any coding AI.

```text
Build this UI component as one self-contained HTML file with inline CSS and JavaScript, no frameworks and no external assets.

Component: "Live Validating Fields". Fields check themselves as you leave them and say exactly what is wrong.

How it works:
A sign-up form with considerate validation. Fields are not checked while pristine; they validate on blur, and after a first error they re-validate on each input so the error clears the moment it is fixed. Valid fields show a drawn tick, invalid ones a cross, a red border and a specific message that expands beneath (grid rows) and is tied to the input with aria-describedby and aria-invalid. A username field checks availability after a debounce with a small spinner. On submit, validate all, shake and focus the first invalid field, or show a success state. Uses novalidate with its own messages.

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
