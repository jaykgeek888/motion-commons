# Copy Button

Copies a snippet; the icon turns into a tick. Group: Buttons and inputs.

- Ready-made file: [copy-button.html](./copy-button.html)

Replace the {{PLACEHOLDERS}}, then paste this into any coding AI.

```text
Build this UI component as one self-contained HTML file with inline CSS and JavaScript, no frameworks and no external assets.

Component: "Copy Button". Copies a snippet; the icon turns into a tick.

How it works:
A copy-to-clipboard control beside a code snippet. On click, write the snippet with navigator.clipboard.writeText; if that fails, select the text so the user can copy by hand. Cross-fade the clipboard icon to a tick that draws itself, pop a "Copied" bubble above the button, announce it in a live region, and reset after 1.8 seconds. Include a larger variant with a text label that changes from "Copy link" to "Copied".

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
