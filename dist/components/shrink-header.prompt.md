# Shrinking Header

Tightens on scroll, hides reading down, returns scrolling up. Group: Navigation and footers.

- Ready-made file: [shrink-header.html](./shrink-header.html)

Replace the {{PLACEHOLDERS}}, then paste this into any coding AI.

```text
Build this UI component as one self-contained HTML file with inline CSS and JavaScript, no frameworks and no external assets.

Component: "Shrinking Header". Tightens on scroll, hides reading down, returns scrolling up.

How it works:
A fixed header that starts wide and transparent. After 40px of scroll it narrows into a floating frosted bar with a smaller logo. Scrolling down past 240px slides it out of view; any upward scroll or keyboard focus brings it straight back. A thin bar at the top shows reading progress. JavaScript only toggles two classes and one variable inside requestAnimationFrame.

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
