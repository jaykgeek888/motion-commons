# Keyboard Shortcut Sheet

Press the question mark key to open a searchable sheet of keyboard shortcuts. Group: Menus and overlays.

- Ready-made file: [shortcut-overlay.html](./shortcut-overlay.html)

Replace the {{PLACEHOLDERS}}, then paste this into any coding AI.

```text
Build this UI component as one self-contained HTML file with inline CSS and JavaScript, no frameworks and no external assets.

Component: "Keyboard Shortcut Sheet". Press the question mark key to open a searchable sheet of keyboard shortcuts.

How it works:
A keyboard shortcut cheat sheet. Pressing "?" anywhere outside a text field, or a visible button, opens a native modal dialog with a search field focused. Shortcuts come from a small array of group, label and keys; each renders as a row with kbd keycaps, laid out in two columns. Typing filters rows by label or key name, hides groups with no matches, and shows a count plus an empty message. The dialog scales in with @starting-style; Esc, the close button and a backdrop click dismiss it and focus returns to where it was.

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
