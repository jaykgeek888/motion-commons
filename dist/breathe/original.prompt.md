# Breathing Guide

A soft circle grows and shrinks to pace a slow breath. Interaction: ambient.

- Ready-made file: [original.html](./original.html) (download it and open it in any browser)
- Preview: ![Breathing Guide](../../public/thumbs/breathe.webp)

Paste the prompt below into ChatGPT, Claude, Gemini or any coding AI. Replace the {{PLACEHOLDERS}} with your own details first.

```text
Build a single, self-contained HTML file (inline CSS and JavaScript, no frameworks, no external assets) for a website hero/section.

Brand: {{BRAND NAME}}
What they offer: {{PRODUCT OR SERVICE}}
Audience: {{TARGET AUDIENCE}}
Colour palette: {{2–4 COLOURS}}
Tone of voice: {{e.g. warm, playful, premium}}

Signature motion — "Breathing Guide":
Layered translucent circles scale on a 4-4-6 breathing cycle (in, hold, out) with eased timing; a label swaps between Breathe in, Hold and Breathe out. A Pause button stops the cycle. Reduced motion shows the label only.

Requirements:
- Write real copy for this brand (headline, supporting line, call to action). No lorem ipsum.
- Draw visuals with CSS, SVG or Canvas so the page works with no image files; if photos would help, use clearly marked placeholders.
- Responsive from 360px to wide desktop.
- Honour prefers-reduced-motion with a calm static fallback.
- Keep animation frame-rate independent (time-based, not frame-based).
- Interactive controls must be keyboard accessible and have visible focus states.
```
