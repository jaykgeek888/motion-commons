# Auto-advancing Feature Tabs

A feature section that steps through its points on a timer, with a bar showing time left. Group: Page sections.

- Ready-made file: [feature-tabs-section.html](./feature-tabs-section.html)

Replace the {{PLACEHOLDERS}}, then paste this into any coding AI.

```text
Build this UI component as one self-contained HTML file with inline CSS and JavaScript, no frameworks and no external assets.

Component: "Auto-advancing Feature Tabs". A feature section that steps through its points on a timer, with a bar showing time left.

How it works:
A feature section with a self-advancing list. Four features are buttons in a column; the active one expands to show its description and a progress bar that fills over six seconds through a CSS animation, whose animationend event advances to the next feature. Hovering or focusing the list pauses the animation, clicking a feature selects it and switches autoplay off permanently, and a pause button gives explicit control. The visual on the right cross-fades and shifts between four CSS-drawn interface sketches. With prefers-reduced-motion the timer never starts. On narrow screens the visual moves above the list.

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
