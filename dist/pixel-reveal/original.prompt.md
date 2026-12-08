# Pixel Sweep Reveal

Chunky pixels clear away in a sweep to reveal the hero. Interaction: load.

- Ready-made file: [original.html](./original.html) (download it and open it in any browser)
- Preview: ![Pixel Sweep Reveal](../../public/thumbs/pixel-reveal.webp)

Paste the prompt below into ChatGPT, Claude, Gemini or any coding AI. Replace the {{PLACEHOLDERS}} with your own details first.

```text
Build a single, self-contained HTML file (inline CSS and JavaScript, no frameworks, no external assets) for a website hero/section.

Brand: {{BRAND NAME}}
What they offer: {{PRODUCT OR SERVICE}}
Audience: {{TARGET AUDIENCE}}
Colour palette: {{2–4 COLOURS}}
Tone of voice: {{e.g. warm, playful, premium}}

Signature motion — "Pixel Sweep Reveal":
A full-screen canvas overlay of large coloured blocks covering an ordinary HTML hero. Each block gets a clear time from its position (a diagonal sweep) plus a little randomness; just before clearing it flashes an accent colour. The first frame is drawn synchronously so the hero never shows early. A Replay button rebuilds and plays again; resize rebuilds the grid. BLOCK sets pixel size. Reduced motion skips the overlay.

Requirements:
- Write real copy for this brand (headline, supporting line, call to action). No lorem ipsum.
- Draw visuals with CSS, SVG or Canvas so the page works with no image files; if photos would help, use clearly marked placeholders.
- Responsive from 360px to wide desktop.
- Honour prefers-reduced-motion with a calm static fallback.
- Keep animation frame-rate independent (time-based, not frame-based).
- Interactive controls must be keyboard accessible and have visible focus states.
```
