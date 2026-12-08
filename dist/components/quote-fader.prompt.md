# Rotating Quote with Faces

One large quote at a time; a timer ring runs round the face of whoever is speaking. Group: Page sections.

- Ready-made file: [quote-fader.html](./quote-fader.html)

Replace the {{PLACEHOLDERS}}, then paste this into any coding AI.

```text
Build this UI component as one self-contained HTML file with inline CSS and JavaScript, no frameworks and no external assets.

Component: "Rotating Quote with Faces". One large quote at a time; a timer ring runs round the face of whoever is speaking.

How it works:
A single-quote testimonial rotator. The quote text cross-fades with a slight rise when the speaker changes. Beneath it a tablist of round avatar buttons; the active one is larger and wrapped by an SVG ring whose stroke-dashoffset is driven from elapsed time over six seconds, after which it advances. Hovering or focusing inside pauses the timer and the ring; a pause button is also provided. Arrow keys move between speakers. The quote region is aria-live polite only when the user changes it, not on auto-advance. No auto-advance under reduced motion.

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
