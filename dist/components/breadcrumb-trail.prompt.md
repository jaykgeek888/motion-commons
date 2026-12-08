# Collapsing Breadcrumbs

A long trail folds its middle into a button that opens the hidden steps. Group: Navigation and footers.

- Ready-made file: [breadcrumb-trail.html](./breadcrumb-trail.html)

Replace the {{PLACEHOLDERS}}, then paste this into any coding AI.

```text
Build this UI component as one self-contained HTML file with inline CSS and JavaScript, no frameworks and no external assets.

Component: "Collapsing Breadcrumbs". A long trail folds its middle into a button that opens the hidden steps.

How it works:
A breadcrumb trail inside a nav landmark with an ordered list and aria-current on the last item. Measure the list against its container; while it overflows, move middle items one at a time into a popover menu behind an ellipsis button, always keeping the first and the last two. The menu opens with a short scale-and-fade, closes on Escape or outside click, and returns focus. Separators are CSS chevrons, not text. Re-evaluate on resize with a ResizeObserver. Include a width control in the demo to show the collapse.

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
