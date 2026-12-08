# Growing Vine

A vine climbs the page as you scroll and opens a flower at each step. Interaction: scroll.

- Ready-made file: [original.html](./original.html) (download it and open it in any browser)
- Preview: ![Growing Vine](../../public/thumbs/vine-grow.webp)

Paste the prompt below into ChatGPT, Claude, Gemini or any coding AI. Replace the {{PLACEHOLDERS}} with your own details first.

```text
Build a single, self-contained HTML file (inline CSS and JavaScript, no frameworks, no external assets) for a website hero/section.

Brand: {{BRAND NAME}}
What they offer: {{PRODUCT OR SERVICE}}
Audience: {{TARGET AUDIENCE}}
Colour palette: {{2–4 COLOURS}}
Tone of voice: {{e.g. warm, playful, premium}}

Signature motion — "Growing Vine":
Pin an SVG in a tall scroll track. A winding stem path is revealed with stroke-dashoffset tied to scroll progress; leaves pop out at set points along it and each of four steps ends in a flower that blooms (petals scale in) when the stem reaches it.

Requirements:
- Write real copy for this brand (headline, supporting line, call to action). No lorem ipsum.
- Draw visuals with CSS, SVG or Canvas so the page works with no image files; if photos would help, use clearly marked placeholders.
- Responsive from 360px to wide desktop.
- Honour prefers-reduced-motion with a calm static fallback.
- Keep animation frame-rate independent (time-based, not frame-based).
- Interactive controls must be keyboard accessible and have visible focus states.
```
