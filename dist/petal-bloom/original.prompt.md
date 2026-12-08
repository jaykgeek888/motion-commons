# Blooming Flower

A flower unfurls ring by ring, turns, then folds shut again. Interaction: load.

- Ready-made file: [original.html](./original.html) (download it and open it in any browser)
- Preview: ![Blooming Flower](../../public/thumbs/petal-bloom.webp)

Paste the prompt below into ChatGPT, Claude, Gemini or any coding AI. Replace the {{PLACEHOLDERS}} with your own details first.

```text
Build a single, self-contained HTML file (inline CSS and JavaScript, no frameworks, no external assets) for a website hero/section.

Brand: {{BRAND NAME}}
What they offer: {{PRODUCT OR SERVICE}}
Audience: {{TARGET AUDIENCE}}
Colour palette: {{2–4 COLOURS}}
Tone of voice: {{e.g. warm, playful, premium}}

Signature motion — "Blooming Flower":
An inline SVG flower beside hero copy, built in script from three rings of bezier petals (outer ring first). Each petal scales open from its base with an overshoot, ring by ring with a small per-petal stagger, holds open while the whole flower turns slowly, then folds back and repeats. Pure CSS keyframes driven by per-petal custom properties (angle, ring, index, twist). Reduced motion shows it fully open and still.

Requirements:
- Write real copy for this brand (headline, supporting line, call to action). No lorem ipsum.
- Draw visuals with CSS, SVG or Canvas so the page works with no image files; if photos would help, use clearly marked placeholders.
- Responsive from 360px to wide desktop.
- Honour prefers-reduced-motion with a calm static fallback.
- Keep animation frame-rate independent (time-based, not frame-based).
- Interactive controls must be keyboard accessible and have visible focus states.
```
