# Docs Tree Navigation

A documentation sidebar with folding groups, a highlighted current page and arrow-key travel. Group: Navigation and footers.

- Ready-made file: [tree-nav.html](./tree-nav.html)

Replace the {{PLACEHOLDERS}}, then paste this into any coding AI.

```text
Build this UI component as one self-contained HTML file with inline CSS and JavaScript, no frameworks and no external assets.

Component: "Docs Tree Navigation". A documentation sidebar with folding groups, a highlighted current page and arrow-key travel.

How it works:
A collapsible tree navigation built from nested data. Groups are buttons with aria-expanded that fold their children with a grid-row transition and a rotating chevron; leaves are links, and the current one has aria-current="page" with a filled background and bolder text rather than an edge stripe. The whole tree is one tab stop with roving tabindex: up and down move through visible items, right expands a group or enters it, left collapses it or jumps to its parent, Home and End go to the ends. Selecting a link updates the current page and a breadcrumb in the content pane. Groups containing the current page open on load.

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
