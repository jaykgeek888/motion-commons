# Drill-down Menu

A phone-style menu where tapping a category slides in its sub-menu, with a back button to return. Group: Navigation and footers.

- Ready-made file: [drill-down-menu.html](./drill-down-menu.html)

Replace the {{PLACEHOLDERS}}, then paste this into any coding AI.

```text
Build this UI component as one self-contained HTML file with inline CSS and JavaScript, no frameworks and no external assets.

Component: "Drill-down Menu". A phone-style menu where tapping a category slides in its sub-menu, with a back button to return.

How it works:
A multi-level drill-down menu generated from a nested data tree. Each level is a panel; choosing a row that has children pushes a new panel that slides in from the right while the previous one shifts left, and a back button or the Esc key pops it with the reverse motion. The container animates its height to match the active panel, a header shows the current level title, and focus moves to the first item of the new level and returns to the originating row when going back. Leaf rows report the full path chosen in a live region. Only the active panel is reachable by keyboard or assistive technology.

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
