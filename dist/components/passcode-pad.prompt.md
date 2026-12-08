# Passcode Pad

A number pad whose dots pop, shake on a wrong code and merge into a tick on the right one. Group: Mobile app motion.

- Ready-made file: [passcode-pad.html](./passcode-pad.html)

Replace the {{PLACEHOLDERS}}, then paste this into any coding AI.

```text
Build this UI component as one self-contained HTML file with inline CSS and JavaScript, no frameworks and no external assets.

Component: "Passcode Pad". A number pad whose dots pop, shake on a wrong code and merge into a tick on the right one.

How it works:
A phone lock screen with four dots and a 3x4 number pad (1 to 9, 0, delete). Pressing a key fills the next dot with a pop (scale 0.4 to 1.25 to 1) and the key flashes. After the fourth digit: if the code is wrong the dot row shakes sideways (six swings over 420ms), the dots clear right to left 60ms apart and a hint line appears; if right, the dots translate to the centre and fade into one circle in which a tick is drawn by stroke-dashoffset, then the lock layer slides up to reveal the home screen with a Lock again button. Physical number keys and Backspace work, and a polite live region reports how many digits are entered, never the digits themselves. The demo code is 2580.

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
