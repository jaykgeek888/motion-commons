# Inline Edit Fields

Profile details that turn into a text box when clicked, saving on Enter and cancelling on Esc. Group: Buttons and inputs.

- Ready-made file: [inline-edit.html](./inline-edit.html)

Replace the {{PLACEHOLDERS}}, then paste this into any coding AI.

```text
Build this UI component as one self-contained HTML file with inline CSS and JavaScript, no frameworks and no external assets.

Component: "Inline Edit Fields". Profile details that turn into a text box when clicked, saving on Enter and cancelling on Esc.

How it works:
A list of inline-editable fields. Each row shows a label and a value as a button; activating it swaps the value for an input holding the same text, focused and selected, with Save and Cancel buttons. Enter or Save commits, Esc or Cancel restores the previous value, and blur commits unless focus moved to Cancel. Validation rejects an empty required value and an invalid email with an inline message tied by aria-describedby and aria-invalid, keeping edit mode open. After saving, focus returns to the value button, a tick animates beside it and a live region announces the change.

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
