# Expanding Plan Picker

Pick a plan and its row opens to show what you get. Group: Page sections.

- Ready-made file: [plan-radio-cards.html](./plan-radio-cards.html)

Replace the {{PLACEHOLDERS}}, then paste this into any coding AI.

```text
Build this UI component as one self-contained HTML file with inline CSS and JavaScript, no frameworks and no external assets.

Component: "Expanding Plan Picker". Pick a plan and its row opens to show what you get.

How it works:
A plan selector for a checkout step, built from a radio group so arrow keys work natively. Each option is a row with name, price and a short tag; the checked row expands (grid-template-rows 0fr to 1fr) to show three features and a note, while the previously open row collapses at the same time. A single absolutely positioned outline element is measured to the checked row and animates its top and height so the highlight appears to slide. A continue button states the chosen plan. Re-measure on resize; no sliding under reduced motion.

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
