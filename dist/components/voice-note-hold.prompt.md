# Hold to Record Voice Note

Hold the mic to record with a live waveform, slide away to cancel, let go to send. Group: Mobile app motion.

- Ready-made file: [voice-note-hold.html](./voice-note-hold.html)

Replace the {{PLACEHOLDERS}}, then paste this into any coding AI.

```text
Build this UI component as one self-contained HTML file with inline CSS and JavaScript, no frameworks and no external assets.

Component: "Hold to Record Voice Note". Hold the mic to record with a live waveform, slide away to cancel, let go to send.

How it works:
A phone chat screen with a composer. Pressing and holding the mic button starts a recording state: the text field is replaced by a bar with a pulsing red dot, a running m:ss timer and a row of bars to which a new random-height bar is added about every 70ms (the demo simulates the microphone level). Dragging left moves the bar with the finger; past 90px it turns into a cancel state (bin icon tilts, bar fades) and releasing there discards the recording. Releasing otherwise sends a voice bubble containing up to 28 of the recorded bar heights and the duration. Recordings under half a second are discarded with a hint. Tapping a voice bubble plays it: the bars fill left to right over its duration. For keyboard users the mic button toggles recording with Enter or Space and Escape cancels.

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
