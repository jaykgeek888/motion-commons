# Fill-in Sentence Form

A sentence with blanks you choose from, so a form reads like plain speech. Group: Text and numbers.

- Ready-made file: [sentence-picker.html](./sentence-picker.html)

Replace the {{PLACEHOLDERS}}, then paste this into any coding AI.

```text
Build this UI component as one self-contained HTML file with inline CSS and JavaScript, no frameworks and no external assets.

Component: "Fill-in Sentence Form". A sentence with blanks you choose from, so a form reads like plain speech.

How it works:
A natural-language form. The sentence is ordinary text with three inline buttons standing for choices; each button shows its current value with a dashed underline and opens a popover listbox positioned under it. Selecting an option swaps the word with a quick vertical roll, closes the list and returns focus to the button. Arrow keys move through options, Enter or Space selects, Escape closes, and clicking outside closes. Each button has an accessible name such as "Type of work: website, change". A summary line and a submit button reflect the choices. The inline buttons wrap with the text on narrow screens.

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
