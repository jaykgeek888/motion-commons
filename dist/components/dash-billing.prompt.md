# Billing Dashboard

Plan card, usage meters that fill, a plan picker with monthly and annual prices, cards on file and invoices. Group: Dashboards and admin.

- Ready-made file: [dash-billing.html](./dash-billing.html)

Replace the {{PLACEHOLDERS}}, then paste this into any coding AI.

```text
Build this UI component as one self-contained HTML file with inline CSS and JavaScript, no frameworks and no external assets.

Component: "Billing Dashboard". Plan card, usage meters that fill, a plan picker with monthly and annual prices, cards on file and invoices.

How it works:
The subscription page of an admin: the current plan with its renewal date, usage meters that fill and turn amber near their limit, a twelve-month spend chart, cards on file and an invoice table. Change plan opens a dialog where a monthly and annual switch rolls every price to its new value and the chosen plan is marked; confirming updates the plan card and the meters behind it. Cards can be made the default or removed, and a toast confirms each change. It sits in a shared admin shell: a dark green sidebar that collapses to icons (and becomes a drawer on small screens), a top bar with search focused by the "/" key, and a light and dark theme remembered between visits. Flat white panels with one-pixel borders on an off-white canvas, one orange accent and one green; the sample content is an invented bike-hire scheme. Everything is drawn with plain HTML, CSS and SVG, with no libraries.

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
