# Priority Navigation

A menu bar that tucks the links that no longer fit into a More menu as space runs out. Group: Navigation and footers.

- Ready-made file: [priority-nav.html](./priority-nav.html)

Replace the {{PLACEHOLDERS}}, then paste this into any coding AI.

```text
Build this UI component as one self-contained HTML file with inline CSS and JavaScript, no frameworks and no external assets.

Component: "Priority Navigation". A menu bar that tucks the links that no longer fit into a More menu as space runs out.

How it works:
A priority-plus navigation bar. All links start in the bar; a ResizeObserver measures available width and moves links from the end into a More dropdown until the rest fit, restoring them in order when space returns, and hides the More button when nothing has overflowed. The More button has aria-expanded and opens a small menu that scales in; Esc and outside clicks close it and return focus. The current page link is marked with aria-current and stays styled in either place. A range input changes the bar width so the behaviour can be seen without resizing the window.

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
