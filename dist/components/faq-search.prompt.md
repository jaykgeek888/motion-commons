# Searchable FAQ

An FAQ you can type into: matching questions stay, and the matching words are highlighted. Group: Page sections.

- Ready-made file: [faq-search.html](./faq-search.html)

Replace the {{PLACEHOLDERS}}, then paste this into any coding AI.

```text
Build this UI component as one self-contained HTML file with inline CSS and JavaScript, no frameworks and no external assets.

Component: "Searchable FAQ". An FAQ you can type into: matching questions stay, and the matching words are highlighted.

How it works:
A searchable FAQ accordion. Questions are buttons with aria-expanded controlling answer panels that open with a grid-row transition. Typing in the search field filters by question and answer text; matched substrings are wrapped in mark elements by a small text-node highlighter that never touches markup, and a question whose match is only in its answer is opened automatically. A live region reports the number of matches and an empty state suggests contacting support. Clearing the field removes highlights and restores the open and closed state from before the search. Slash focuses the search field.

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
