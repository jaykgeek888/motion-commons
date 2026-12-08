# Recipe Scaler Card

A recipe card where changing the servings rescales every ingredient, fractions included. Group: Cards and galleries.

- Ready-made file: [recipe-scaler-card.html](./recipe-scaler-card.html)

Replace the {{PLACEHOLDERS}}, then paste this into any coding AI.

```text
Build this UI component as one self-contained HTML file with inline CSS and JavaScript, no frameworks and no external assets.

Component: "Recipe Scaler Card". A recipe card where changing the servings rescales every ingredient, fractions included.

How it works:
A recipe card with live scaling. Ingredients are stored as base amounts for four servings with a unit; a stepper changes servings between 1 and 12 and each quantity is recomputed and formatted as a mixed number using the nearest quarter or third (rendered with fraction glyphs), with grams rounded to sensible steps. Changed quantities flash briefly. Each ingredient is a checkbox row that strikes through when ticked, and a progress line shows how many are in the bowl. The stepper buttons disable at the limits and the servings value is announced.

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
