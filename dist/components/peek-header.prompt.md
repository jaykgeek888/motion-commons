# Hide and Peek Header

The header slides away as you read down and returns the moment you scroll up. Group: Navigation and footers.

- Ready-made file: [peek-header.html](./peek-header.html)

Replace the {{PLACEHOLDERS}}, then paste this into any coding AI.

```text
Build this UI component as one self-contained HTML file with inline CSS and JavaScript, no frameworks and no external assets.

Component: "Hide and Peek Header". The header slides away as you read down and returns the moment you scroll up.

How it works:
A sticky header that hides on scroll down and reappears on scroll up. Track the scroll direction with a small threshold (about 6px) so tiny jitters do not flip it; hide by translating the header up by its own height, and show it again on any upward movement or near the top of the page. Add a border and shadow only after the page has scrolled. Keep it visible while focus is inside it or its menu is open, and never animate under reduced motion (keep it fixed and visible).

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
