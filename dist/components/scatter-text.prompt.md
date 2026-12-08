# Scattering Letters

Letters that scoot away from the pointer and spring back into the word. Group: Text and numbers.

- Ready-made file: [scatter-text.html](./scatter-text.html)

Replace the {{PLACEHOLDERS}}, then paste this into any coding AI.

```text
Build this UI component as one self-contained HTML file with inline CSS and JavaScript, no frameworks and no external assets.

Component: "Scattering Letters". Letters that scoot away from the pointer and spring back into the word.

How it works:
A headline whose letters repel the pointer. The text is split into inline-block spans (grouped by word so lines still wrap), hidden from assistive technology while the heading keeps the phrase in aria-label. On pointer movement each letter within a radius gets a target offset away from the pointer plus a small rotation; a spring simulation in requestAnimationFrame moves letters toward their targets and back to rest, and the loop stops itself once everything is still. Letter centres are cached and re-measured on resize. Touch drags work the same way, and reduced motion disables the effect entirely.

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
