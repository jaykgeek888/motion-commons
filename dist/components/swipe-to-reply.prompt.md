# Swipe to Reply

Pull a message sideways to quote it: an arrow fills behind it and the quote slides in above the keyboard. Group: Mobile app motion.

- Ready-made file: [swipe-to-reply.html](./swipe-to-reply.html)

Replace the {{PLACEHOLDERS}}, then paste this into any coding AI.

```text
Build this UI component as one self-contained HTML file with inline CSS and JavaScript, no frameworks and no external assets.

Component: "Swipe to Reply". Pull a message sideways to quote it: an arrow fills behind it and the quote slides in above the keyboard.

How it works:
A phone chat screen with a text field. Dragging any bubble to the right moves it at 60% of the pointer distance, capped at 72px; vertical drags are ignored. A round reply arrow sits behind the bubble and scales from 0.4 to 1 with the pull, and turns solid accent colour once the pull passes 48px. Releasing springs the bubble back (stiffness 300, damping 22). If the threshold was passed, a quote bar with the sender and first line of that message slides up above the field over 260ms and the field takes focus; a close button removes it. Sending adds a bubble that shows the quote in a tinted block above the new text, and the list keeps its newest seven messages. Each bubble is also a button, so Enter on it starts a reply without dragging. Escape cancels the quote.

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
