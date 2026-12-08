# AI Prompt Box

A chat input that grows, with chips, a thinking line and typed replies. Group: Buttons and inputs.

- Ready-made file: [prompt-box.html](./prompt-box.html)

Replace the {{PLACEHOLDERS}}, then paste this into any coding AI.

```text
Build this UI component as one self-contained HTML file with inline CSS and JavaScript, no frameworks and no external assets.

Component: "AI Prompt Box". A chat input that grows, with chips, a thinking line and typed replies.

How it works:
A chat composer: an auto-growing textarea (Enter sends, Shift+Enter adds a line), toggle chips with aria-pressed, and a round send button that is grey when empty and coloured when there is text. Sending adds the user bubble with a pop, then an assistant bubble showing "Thinking" with a moving shimmer, then the answer typed word by word. Keep the reply behind one async function so a real backend can be plugged in.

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
