# Type-to-confirm Dialog

A delete dialog that only unlocks once you type the name of the thing you are deleting. Group: Menus and overlays.

- Ready-made file: [confirm-dialog.html](./confirm-dialog.html)

Replace the {{PLACEHOLDERS}}, then paste this into any coding AI.

```text
Build this UI component as one self-contained HTML file with inline CSS and JavaScript, no frameworks and no external assets.

Component: "Type-to-confirm Dialog". A delete dialog that only unlocks once you type the name of the thing you are deleting.

How it works:
A destructive confirmation built on the native dialog element with showModal. Each list row has a Delete button that opens the dialog with that item name; the confirm button is disabled until the text field matches the name exactly, while a progress bar fills as matching characters are typed and turns red on a mismatch. Confirming closes the dialog, collapses the row with a height animation and announces the result in a live region. Cancel, Esc and a backdrop click all close without deleting and return focus to the row button. The dialog scales in with @starting-style.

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
