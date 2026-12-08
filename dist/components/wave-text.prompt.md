# Rippling Wave Text

Letters bob in a travelling wave, and the wave swells where you point. Group: Text and numbers.

- Ready-made file: [wave-text.html](./wave-text.html)

Replace the {{PLACEHOLDERS}}, then paste this into any coding AI.

```text
Build this UI component as one self-contained HTML file with inline CSS and JavaScript, no frameworks and no external assets.

Component: "Rippling Wave Text". Letters bob in a travelling wave, and the wave swells where you point.

How it works:
A headline whose letters ride a sine wave. Split into letter spans (words kept unbreakable); in a requestAnimationFrame loop, set each letter's translateY from sin(time * speed - index * 0.45) times an amplitude, and add a bump with Gaussian falloff around the pointer's horizontal position that also rotates the letter slightly. Amplitude eases up while hovered. Keep the readable text in aria-label, pause when the tab is hidden or the element is off screen, and render static text under reduced motion.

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
