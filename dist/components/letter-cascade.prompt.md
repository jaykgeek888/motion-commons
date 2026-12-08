# Letter Cascade Heading

Each letter drops into place in turn, with a small overshoot. Group: Text and numbers.

- Ready-made file: [letter-cascade.html](./letter-cascade.html)

Replace the {{PLACEHOLDERS}}, then paste this into any coding AI.

```text
Build this UI component as one self-contained HTML file with inline CSS and JavaScript, no frameworks and no external assets.

Component: "Letter Cascade Heading". Each letter drops into place in turn, with a small overshoot.

How it works:
An entrance animation for headings. Split the text into word spans (inline-block, no wrapping inside) and letter spans; each letter starts translated down 110% and rotated a few degrees inside an overflow-hidden word wrapper, and animates to rest with a springy cubic-bezier and a 28ms stagger using a custom property index. Trigger once with an IntersectionObserver. Keep the original text in aria-label on the heading and hide the spans from assistive tech. Provide three variants in the demo (rise, drop from above, fade and blur) and a replay button. No animation under reduced motion.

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
