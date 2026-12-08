# Promo Code Field

Enter a code and the discount tears off as a ticket and the price drops. Group: Page sections.

- Ready-made file: [promo-code.html](./promo-code.html)

Replace the {{PLACEHOLDERS}}, then paste this into any coding AI.

```text
Build this UI component as one self-contained HTML file with inline CSS and JavaScript, no frameworks and no external assets.

Component: "Promo Code Field". Enter a code and the discount tears off as a ticket and the price drops.

How it works:
An order summary with a promo code form. Submitting validates the code against a small table after a short simulated delay with a spinner in the button. On success, hide the form and show a perforated ticket tag with the code, the saving and a remove button; add a discount line that expands in; strike through the old total and count the new total down. On failure, shake the field once, mark it aria-invalid and show a specific message linked with aria-describedby. Removing the code restores everything and returns focus to the field. Codes are case-insensitive and trimmed.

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
