# Split-Flap Board

A departure board flips letter by letter through destinations. Interaction: load.

- Ready-made file: [original.html](./original.html) (download it and open it in any browser)
- Preview: ![Split-Flap Board](../../public/thumbs/split-flap.webp)

Paste the prompt below into ChatGPT, Claude, Gemini or any coding AI. Replace the {{PLACEHOLDERS}} with your own details first.

```text
Build a single, self-contained HTML file (inline CSS and JavaScript, no frameworks, no external assets) for a website hero/section.

Brand: {{BRAND NAME}}
What they offer: {{PRODUCT OR SERVICE}}
Audience: {{TARGET AUDIENCE}}
Colour palette: {{2–4 COLOURS}}
Tone of voice: {{e.g. warm, playful, premium}}

Signature motion — "Split-Flap Board":
Build a departure board of character cells (16 columns × 5 rows). Each cell has a top and bottom half; when its target changes it steps one character at a time through a fixed alphabet every ~70 ms, and each step drops a top flap with a quick rotateX(-90deg) animation. Rows show the brand's destinations or products plus a time; every few seconds the list shifts by one and the clock advances. Under reduced motion cells jump straight to their target.

Requirements:
- Write real copy for this brand (headline, supporting line, call to action). No lorem ipsum.
- Draw visuals with CSS, SVG or Canvas so the page works with no image files; if photos would help, use clearly marked placeholders.
- Responsive from 360px to wide desktop.
- Honour prefers-reduced-motion with a calm static fallback.
- Keep animation frame-rate independent (time-based, not frame-based).
- Interactive controls must be keyboard accessible and have visible focus states.
```
