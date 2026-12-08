# Stretch and Collapse Header

A tall photo header that shrinks into a bar as you scroll and stretches when you pull. Group: Mobile app motion.

- Ready-made file: [stretch-collapse-header.html](./stretch-collapse-header.html)

Replace the {{PLACEHOLDERS}}, then paste this into any coding AI.

```text
Build this UI component as one self-contained HTML file with inline CSS and JavaScript, no frameworks and no external assets.

Component: "Stretch and Collapse Header". A tall photo header that shrinks into a bar as you scroll and stretches when you pull.

How it works:
A phone profile screen with a 230px picture header over a list. One scroll position drives everything: from 0 to 150px the header height goes 230 to 80, the name block scales 1 to 0.68 from its bottom-left corner, the sub-line fades out by halfway and a dark scrim over the picture goes 0.15 to 0.6. Below 0 (pulling down) the header grows by the pull and the picture scales up, with the pull damped to 45 percent; on release a spring returns it to 0. Dragging has inertia (velocity kept on release, multiplied by 0.95 each frame). The wheel and Arrow, Page, Home and End keys move the same position, clamped to the content.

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
