# Download Progress Button

The button becomes its own progress bar, then says done. Group: Buttons and inputs.

- Ready-made file: [progress-button.html](./progress-button.html)

Replace the {{PLACEHOLDERS}}, then paste this into any coding AI.

```text
Build this UI component as one self-contained HTML file with inline CSS and JavaScript, no frameworks and no external assets.

Component: "Download Progress Button". The button becomes its own progress bar, then says done.

How it works:
A download button that shows progress inside itself. On click, a darker fill grows from the left behind the label, the label becomes a tabular percentage, and the icon bobs. Expose progress with role="progressbar" values on an inner element and announce start and finish in a live region. Clicking while in progress cancels and drains the fill. On completion it changes to a green "Open file" state. Drive the fill from elapsed time with an eased curve that slows near the end, like a real transfer.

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
