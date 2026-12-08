# Typing Code Window

A code window that types out a snippet with syntax colours and a blinking caret. Group: Text and numbers.

- Ready-made file: [typing-code-block.html](./typing-code-block.html)

Replace the {{PLACEHOLDERS}}, then paste this into any coding AI.

```text
Build this UI component as one self-contained HTML file with inline CSS and JavaScript, no frameworks and no external assets.

Component: "Typing Code Window". A code window that types out a snippet with syntax colours and a blinking caret.

How it works:
An animated code sample. The snippet is stored as an array of token text and token type; a typing loop appends one character at a time into coloured spans inside a pre element, with a blinking caret, slightly longer pauses at line ends, and a line-number gutter that grows as lines appear. The complete code also exists in a visually hidden pre for assistive technology, and the Copy button always copies the whole snippet, confirming with a tick. A Replay button restarts the typing. With reduced motion the full snippet is shown immediately. The window scrolls horizontally on narrow screens.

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
