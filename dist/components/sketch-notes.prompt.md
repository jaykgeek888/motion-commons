# Hand-drawn Callouts

A product shot gets circled, arrowed and annotated by hand. Group: Page sections.

- Ready-made file: [sketch-notes.html](./sketch-notes.html)

Replace the {{PLACEHOLDERS}}, then paste this into any coding AI.

```text
Build this UI component as one self-contained HTML file with inline CSS and JavaScript, no frameworks and no external assets.

Component: "Hand-drawn Callouts". A product shot gets circled, arrowed and annotated by hand.

How it works:
A product screenshot (here a drawn mock UI) with an SVG overlay stretched to fit. When the section scrolls into view, callouts play one after another: a loose loop circles a feature, a curved arrow draws toward it (stroke-dashoffset, non-scaling stroke), and a handwritten note writes in with a stepped clip-path reveal. Notes are positioned in percentages. A button draws them again. Reduced motion shows everything drawn.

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
