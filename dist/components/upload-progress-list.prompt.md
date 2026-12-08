# Upload Progress List

Files upload one under another with their own bar, a cancel button and a retry when one fails. Group: Buttons and inputs.

- Ready-made file: [upload-progress-list.html](./upload-progress-list.html)

Replace the {{PLACEHOLDERS}}, then paste this into any coding AI.

```text
Build this UI component as one self-contained HTML file with inline CSS and JavaScript, no frameworks and no external assets.

Component: "Upload Progress List". Files upload one under another with their own bar, a cancel button and a retry when one fails.

How it works:
An upload queue. A real file input (plus a button that adds sample files) creates one row per file with a type badge, name, formatted size, a progress bar using role="progressbar" with live aria-valuenow, a percentage and a cancel button. Each row advances on its own timer at a speed based on file size; on completion the bar turns green and the cancel button becomes a tick, cancelling collapses the row, and files flagged to fail stop part-way with an error message and a Retry button that restarts them. A header summarises how many are done and uploading in a live region. Timers stand in for XMLHttpRequest progress events and no data is sent anywhere.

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
