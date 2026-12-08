# Signature Pad

A box to sign in with a finger, pen or mouse, with undo, clear and a typed-name fallback. Group: Buttons and inputs.

- Ready-made file: [signature-pad.html](./signature-pad.html)

Replace the {{PLACEHOLDERS}}, then paste this into any coding AI.

```text
Build this UI component as one self-contained HTML file with inline CSS and JavaScript, no frameworks and no external assets.

Component: "Signature Pad". A box to sign in with a finger, pen or mouse, with undo, clear and a typed-name fallback.

How it works:
A signature capture field on a canvas. Pointer events with pointer capture record strokes as point lists; each stroke is drawn with quadratic curves through midpoints and a line width that narrows with speed, and the canvas is scaled for device pixel ratio and redrawn from the stored strokes on resize. Controls: undo last stroke, clear, and a switch to a typed-name mode that renders the name in a cursive font as the accessible alternative. The Accept button stays disabled until there is a signature or a typed name, and a live region confirms acceptance. touch-action none prevents the page scrolling while signing.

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
