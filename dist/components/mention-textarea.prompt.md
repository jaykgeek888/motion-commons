# Mention Suggestions

A comment box that offers a list of people as soon as you type an @ sign. Group: Buttons and inputs.

- Ready-made file: [mention-textarea.html](./mention-textarea.html)

Replace the {{PLACEHOLDERS}}, then paste this into any coding AI.

```text
Build this UI component as one self-contained HTML file with inline CSS and JavaScript, no frameworks and no external assets.

Component: "Mention Suggestions". A comment box that offers a list of people as soon as you type an @ sign.

How it works:
A textarea with @mention autocomplete. On input the script looks back from the caret for an @ followed by word characters, filters a people list by name, and shows a listbox of up to five results with avatar initials, role text and the matched letters in bold. The textarea uses aria-controls, aria-expanded and aria-activedescendant so focus stays in the text while up and down arrows move the active option; Enter or Tab replaces the typed fragment with the full name and a space, Esc closes, and pointer selection works too. A counter of people mentioned updates in a live region, and an empty result shows a no-match row.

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
