# Turning Phone

A 3D phone sways in space and you can drag it round. Interaction: drag.

- Ready-made file: [original.html](./original.html) (download it and open it in any browser)
- Preview: ![Turning Phone](../../public/thumbs/orbit-phone.webp)

Paste the prompt below into ChatGPT, Claude, Gemini or any coding AI. Replace the {{PLACEHOLDERS}} with your own details first.

```text
Build a single, self-contained HTML file (inline CSS and JavaScript, no frameworks, no external assets) for a website hero/section.

Brand: {{BRAND NAME}}
What they offer: {{PRODUCT OR SERVICE}}
Audience: {{TARGET AUDIENCE}}
Colour palette: {{2–4 COLOURS}}
Tone of voice: {{e.g. warm, playful, premium}}

Signature motion — "Turning Phone":
A phone built only from CSS 3D: a front face with an app screen, a back face, and a stack of thin edge slices for thickness, inside a perspective stage. It sways around its vertical axis on a slow sine; dragging sideways spins it with momentum, the arrow keys nudge it, and after a pause it eases back to the sway. A glare layer brightens with the angle and a floor shadow stretches. The screen feed scrolls slowly up and down. Stage is focusable with an aria-label.

Requirements:
- Write real copy for this brand (headline, supporting line, call to action). No lorem ipsum.
- Draw visuals with CSS, SVG or Canvas so the page works with no image files; if photos would help, use clearly marked placeholders.
- Responsive from 360px to wide desktop.
- Honour prefers-reduced-motion with a calm static fallback.
- Keep animation frame-rate independent (time-based, not frame-based).
- Interactive controls must be keyboard accessible and have visible focus states.
```
