# Turning Phone (Record label style)

A 3D phone sways in space and you can drag it round. Interaction: drag.

- Ready-made file: [music.html](./music.html) (download it and open it in any browser)
- Preview: ![Turning Phone](../../public/thumbs/orbit-phone--music.webp)

Paste the prompt below into ChatGPT, Claude, Gemini or any coding AI. It is pre-filled for the fictional brand in this style: swap in your own details.

```text
Build a single, self-contained HTML file (inline CSS and JavaScript, no frameworks, no external assets) for a website hero/section.

Brand: Low Tide Records
What they offer: Pressed on heavyweight vinyl, mastered for headphones, released when they are ready.
Audience: Independent label · est. 2011
Colour palette: #121019, #f6f1ff, #ff5c8a, #ffb347
Tone of voice: record label, bold and moody

Visual style (from the "Record label" variant; adapt freely):
- Typography: uppercase, sans-serif display headings, weight 800; system font stacks only.
- Dark background #121019, text #f6f1ff, accents #ff5c8a and #ffb347.
- Illustrations: flat inline SVG icons with thick dark outlines on soft tinted square boards (dots, stripes or an arch behind), one per product.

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
