# Expanding Row Table

Rows that open to show their detail underneath, with a smooth height change. Group: Data and feedback.

- Ready-made file: [expand-rows-table.html](./expand-rows-table.html)

Replace the {{PLACEHOLDERS}}, then paste this into any coding AI.

```text
Build this UI component as one self-contained HTML file with inline CSS and JavaScript, no frameworks and no external assets.

Component: "Expanding Row Table". Rows that open to show their detail underneath, with a smooth height change.

How it works:
A table whose rows expand in place. Every summary row starts with a chevron button carrying aria-expanded and aria-controls; activating it toggles a following detail row whose content sits in a grid wrapper that animates from 0fr to 1fr, so the height change is smooth without measuring. The chevron rotates and the summary row keeps a tint while open. The detail shows a short breakdown list and a note. Collapsed detail content is hidden from assistive technology and the Tab order, multiple rows may be open together, and an "expand all" button toggles everything.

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
