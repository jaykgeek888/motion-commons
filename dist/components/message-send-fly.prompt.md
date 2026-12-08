# Message Send and Typing Bubble

Your message lifts out of the text field into the chat, then a typing bubble grows into the reply. Group: Mobile app motion.

- Ready-made file: [message-send-fly.html](./message-send-fly.html)

Replace the {{PLACEHOLDERS}}, then paste this into any coding AI.

```text
Build this UI component as one self-contained HTML file with inline CSS and JavaScript, no frameworks and no external assets.

Component: "Message Send and Typing Bubble". Your message lifts out of the text field into the chat, then a typing bubble grows into the reply.

How it works:
A phone chat screen with a working text field. The send button scales in when the field has text and out when it is empty. On send the new bubble is added to the list, then moved back with a transform to the position and width of the text field and released, so it glides up to its place over 420ms (first-last-invert-play); the bubbles above shift by the same technique. After 700ms a typing bubble appears on the other side with three dots bouncing in sequence; 1.4 seconds later its width and height animate to the size of the reply and the dots cross-fade into the text. Replies come from a short rotating list. Enter sends, the list keeps the newest eight bubbles, and new messages are announced to screen readers.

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
