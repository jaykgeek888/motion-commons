# Expanding Search Nav

The search icon grows into a full field while the links step aside. Group: Navigation and footers.

- Ready-made file: [search-expand-nav.html](./search-expand-nav.html)

Replace the {{PLACEHOLDERS}}, then paste this into any coding AI.

```text
Build this UI component as one self-contained HTML file with inline CSS and JavaScript, no frameworks and no external assets.

Component: "Expanding Search Nav". The search icon grows into a full field while the links step aside.

How it works:
A navigation bar with an expanding search. The search control is a real form whose input has zero width until opened; on open, the bar adds a class that fades and shifts the links, the input grows to fill the freed space with a width transition, and focus moves into it. "/" opens it from anywhere outside a text field, Escape closes and returns focus to the icon button, and blurring with an empty value also closes. Suggest three recent searches beneath as chips that fill the field. Links stay in the DOM but are inert while hidden.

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
