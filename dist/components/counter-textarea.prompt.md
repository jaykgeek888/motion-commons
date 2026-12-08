# Growing Textarea with Counter

The box grows as you write and a ring shows how much room is left. Group: Buttons and inputs.

- Ready-made file: [counter-textarea.html](./counter-textarea.html)

Replace the {{PLACEHOLDERS}}, then paste this into any coding AI.

```text
Build this UI component as one self-contained HTML file with inline CSS and JavaScript, no frameworks and no external assets.

Component: "Growing Textarea with Counter". The box grows as you write and a ring shows how much room is left.

How it works:
A message composer. The textarea auto-sizes to its content up to a maximum height (set height to auto, then to scrollHeight). A circular SVG counter fills by stroke-dashoffset as characters are used out of 280; the last 20 show the remaining number inside the ring and turn it amber, and going over turns it red, shows a negative number, highlights the overflowing text count and disables the send button. The count is announced politely only at thresholds (20 left, 0 left, over), not on every keystroke. Ctrl or Cmd plus Enter sends.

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
