# Share Dialog

A share dialog with a copy-link field, an access setting and an invite list. Group: Menus and overlays.

- Ready-made file: [share-sheet.html](./share-sheet.html)

Replace the {{PLACEHOLDERS}}, then paste this into any coding AI.

```text
Build this UI component as one self-contained HTML file with inline CSS and JavaScript, no frameworks and no external assets.

Component: "Share Dialog". A share dialog with a copy-link field, an access setting and an invite list.

How it works:
A share dialog on the native dialog element. A read-only link field sits next to a Copy button that writes to the clipboard and morphs to a ticked "Copied" state for two seconds. A segmented control switches link access between invited-only and anyone-with-link, updating the explanatory line. An email form validates the address, then adds the person to a list with a generated initial avatar and a slide-in animation; each person has a remove button, and duplicates are rejected with an inline message. Esc, the close button and a backdrop click close the dialog and return focus to the Share button.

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
