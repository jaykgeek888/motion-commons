# Morph Tabs

An underline slides between tabs while the panel resizes. Group: Navigation and footers.

- Ready-made file: [morph-tabs.html](./morph-tabs.html)

Replace the {{PLACEHOLDERS}}, then paste this into any coding AI.

```text
Build this UI component as one self-contained HTML file with inline CSS and JavaScript, no frameworks and no external assets.

Component: "Morph Tabs". An underline slides between tabs while the panel resizes.

How it works:
Accessible tabs (tablist, tab, tabpanel, roving tabindex; arrow keys, Home and End). An underline element is measured from the selected tab and moves with a springy transition on transform and width. On change, lock the panel container to its current pixel height, swap panels, slide the new one in from the side you moved towards, animate the container to the new height, then release it back to auto on transitionend.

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
