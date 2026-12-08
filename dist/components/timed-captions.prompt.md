# Word-by-word Captions

Short-video captions that highlight each word as it is spoken. Group: Text and numbers.

- Ready-made file: [timed-captions.html](./timed-captions.html)

Replace the {{PLACEHOLDERS}}, then paste this into any coding AI.

```text
Build this UI component as one self-contained HTML file with inline CSS and JavaScript, no frameworks and no external assets.

Component: "Word-by-word Captions". Short-video captions that highlight each word as it is spoken.

How it works:
A vertical video frame with captions shown two or three words at a time. A CUES array of [seconds, word] drives everything: the current group pops in and the spoken word sits on a coloured pill, slightly tilted and scaled. A play/pause button and a real range input scrub through the clip, with a time readout. The full transcript is in a visually hidden paragraph. The clip is a drawn placeholder you can swap for a video and read its currentTime instead.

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
