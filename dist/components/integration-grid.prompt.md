# Integration Grid

A searchable wall of app tiles with category chips and a connect button on each. Group: Page sections.

- Ready-made file: [integration-grid.html](./integration-grid.html)

Replace the {{PLACEHOLDERS}}, then paste this into any coding AI.

```text
Build this UI component as one self-contained HTML file with inline CSS and JavaScript, no frameworks and no external assets.

Component: "Integration Grid". A searchable wall of app tiles with category chips and a connect button on each.

How it works:
An integrations directory. Tiles come from an array of name, category and one-line description, each with a generated monogram icon in its own colour. A search field and category chips filter together; tiles that no longer match scale down and are removed from layout, matching ones pop in with a short stagger, a live region reports the count and an empty state offers to clear the filters. Each tile has a Connect toggle button with aria-pressed that swaps to a ticked "Connected" style and updates a running total in the header. All names are invented placeholders.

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
