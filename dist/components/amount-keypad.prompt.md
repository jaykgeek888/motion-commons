# Amount Keypad

A money keypad where each digit pops in, the figure shrinks to fit, and going over the limit shakes it. Group: Mobile app motion.

- Ready-made file: [amount-keypad.html](./amount-keypad.html)

Replace the {{PLACEHOLDERS}}, then paste this into any coding AI.

```text
Build this UI component as one self-contained HTML file with inline CSS and JavaScript, no frameworks and no external assets.

Component: "Amount Keypad". A money keypad where each digit pops in, the figure shrinks to fit, and going over the limit shakes it.

How it works:
A phone request-money screen with a large amount and a 12-key pad (1 to 9, decimal point, 0, delete). The amount is stored as a string and rendered character by character with thousands separators; the newest character scales in from 0.4 with a slight overshoot. The figure is scaled with a transform so its width never exceeds the screen: scale is the smaller of 1 and available width divided by its natural width, with a 200ms transition. Rules: at most two decimal places, one decimal point, no leading zeros, and a limit of 5,000; a key that would break a rule is refused, the figure shakes for 350ms and a line of text says which rule. Delete removes the last character; holding it for 500ms clears the amount. The Request button is disabled at zero and shows the formatted amount otherwise. Hardware number keys, the point key, Backspace and Enter work too.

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
