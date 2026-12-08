# Double Tap to Seek

Double tap either side of a video to skip ten seconds, with a ripple and a count that adds up. Group: Mobile app motion.

- Ready-made file: [double-tap-seek.html](./double-tap-seek.html)

Replace the {{PLACEHOLDERS}}, then paste this into any coding AI.

```text
Build this UI component as one self-contained HTML file with inline CSS and JavaScript, no frameworks and no external assets.

Component: "Double Tap to Seek". Double tap either side of a video to skip ten seconds, with a ripple and a count that adds up.

How it works:
A phone video player with an animated stand-in picture, a play button, a progress bar and a time readout. A tap on the picture waits 260ms: if a second tap lands on the same half in that time it seeks 10 seconds (right half forward, left half back); otherwise the single tap toggles the controls. After a seek, further single taps on that half within 700ms each add another 10 seconds. Every seek plays a half-ellipse ripple from that screen edge, three chevrons that light in sequence, and a label with the running total (for example +30 seconds) that fades after 700ms. The progress bar is a slider: dragging moves the thumb with a time bubble above it and seeks on release; Left and Right arrows seek 5 seconds. Space or the play button toggles playback, which advances the time and moves the picture. Controls hide themselves 2.5 seconds after the last interaction while playing.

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
