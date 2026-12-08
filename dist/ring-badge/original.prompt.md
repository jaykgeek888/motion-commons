# Spinning Badge

A gradient headline with a round text badge that turns and speeds up on hover. Interaction: pointer.

- Ready-made file: [original.html](./original.html) (download it and open it in any browser)
- Preview: ![Spinning Badge](../../public/thumbs/ring-badge.webp)

Paste the prompt below into ChatGPT, Claude, Gemini or any coding AI. Replace the {{PLACEHOLDERS}} with your own details first.

```text
Build a single, self-contained HTML file (inline CSS and JavaScript, no frameworks, no external assets) for a website hero/section.

Brand: {{BRAND NAME}}
What they offer: {{PRODUCT OR SERVICE}}
Audience: {{TARGET AUDIENCE}}
Colour palette: {{2–4 COLOURS}}
Tone of voice: {{e.g. warm, playful, premium}}

Signature motion — "Spinning Badge":
A hero with two typographic details. The headline uses background-clip: text with a wide multi-stop gradient whose position animates slowly back and forth. A circular badge link is built from SVG textPath on a circle so the words follow the ring; it rotates continuously with a CSS animation, and on hover or focus the rotation rate smoothly triples using the Web Animations API playbackRate, while the centre arrow nudges. The badge has an accessible name and the SVG text is hidden from assistive tech. No rotation under reduced motion.

Requirements:
- Write real copy for this brand (headline, supporting line, call to action). No lorem ipsum.
- Draw visuals with CSS, SVG or Canvas so the page works with no image files; if photos would help, use clearly marked placeholders.
- Responsive from 360px to wide desktop.
- Honour prefers-reduced-motion with a calm static fallback.
- Keep animation frame-rate independent (time-based, not frame-based).
- Interactive controls must be keyboard accessible and have visible focus states.
```
