# Password Reveal Field

A password box with an eye that opens and closes, a Caps Lock warning and a live checklist of the rules. Group: Buttons and inputs.

- Ready-made file: [password-reveal.html](./password-reveal.html)

Replace the {{PLACEHOLDERS}}, then paste this into any coding AI.

```text
Build this UI component as one self-contained HTML file with inline CSS and JavaScript, no frameworks and no external assets.

Component: "Password Reveal Field". A password box with an eye that opens and closes, a Caps Lock warning and a live checklist of the rules.

How it works:
A new-password field. A toggle button with aria-pressed switches the input between password and text types while keeping the caret position; its icon is an SVG eye whose pupil scales away and whose strike line draws in via stroke-dashoffset. Caps Lock is detected with getModifierState on key events and shown in an inline warning. A checklist of four rules (length, a number, upper and lower case, a symbol) updates on input with ticks that draw in, a four-segment strength bar fills and changes colour, and a polite live region reports how many rules are met. The submit button enables only when all rules pass.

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
