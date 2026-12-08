# Context Menu

A right-click menu with a submenu, shortcuts and full keyboard control. Group: Menus and overlays.

- Ready-made file: [context-menu.html](./context-menu.html)

Replace the {{PLACEHOLDERS}}, then paste this into any coding AI.

```text
Build this UI component as one self-contained HTML file with inline CSS and JavaScript, no frameworks and no external assets.

Component: "Context Menu". A right-click menu with a submenu, shortcuts and full keyboard control.

How it works:
A custom context menu. The contextmenu event on a zone opens a role="menu" list at the pointer, clamped so it never leaves the viewport; a visible dots button opens the same menu for people who cannot right-click, and a 500ms touch hold does the same. Items are buttons with role="menuitem" and a right-aligned shortcut hint; one item has aria-haspopup and opens a nested submenu on hover, click or the right arrow, flipping to the left when there is no room. Up and down arrows cycle, left closes the submenu, Esc closes and returns focus, and a click outside dismisses. The menu scales in from the corner nearest the pointer.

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
