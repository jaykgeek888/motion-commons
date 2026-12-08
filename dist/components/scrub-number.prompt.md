# Scrub Number Fields

Number fields you change by dragging their label sideways, as in design tools. Group: Buttons and inputs.

- Ready-made file: [scrub-number.html](./scrub-number.html)

Replace the {{PLACEHOLDERS}}, then paste this into any coding AI.

```text
Build this UI component as one self-contained HTML file with inline CSS and JavaScript, no frameworks and no external assets.

Component: "Scrub Number Fields". Number fields you change by dragging their label sideways, as in design tools.

How it works:
Design-tool style scrubbable number inputs. Each field pairs a drag handle label with a number input: pressing the label captures the pointer and horizontal movement changes the value by its step, multiplied by ten with Shift and by a tenth with Alt, clamped to min and max, with an ew-resize cursor applied to the page for the duration. The inputs remain ordinary labelled number fields, so typing, arrow keys and Page Up and Down work, and invalid entries are clamped on blur. Four fields (width, height, corner radius, rotation) drive CSS custom properties on a preview shape whose size readout updates live.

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
