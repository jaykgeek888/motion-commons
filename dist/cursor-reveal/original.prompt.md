# Spotlight Paint Reveal

Paint with the cursor to reveal a second scene underneath. Interaction: pointer.

- Ready-made file: [original.html](./original.html) (download it and open it in any browser)
- Preview: ![Spotlight Paint Reveal](../../public/thumbs/cursor-reveal.webp)

Paste the prompt below into ChatGPT, Claude, Gemini or any coding AI. Replace the {{PLACEHOLDERS}} with your own details first.

```text
Build a single, self-contained HTML file (inline CSS and JavaScript, no frameworks, no external assets) for a website hero/section.

Brand: {{BRAND NAME}}
What they offer: {{PRODUCT OR SERVICE}}
Audience: {{TARGET AUDIENCE}}
Colour palette: {{2–4 COLOURS}}
Tone of voice: {{e.g. warm, playful, premium}}

Signature motion — "Spotlight Paint Reveal":
Stack two full-screen scenes (e.g. day and night versions of the brand). The top scene uses a CSS mask image generated from an off-screen canvas: pointer movement stamps soft radial brushes along the interpolated path, and the mask slowly fades back each frame. Skip mask updates when idle for performance.

Requirements:
- Write real copy for this brand (headline, supporting line, call to action). No lorem ipsum.
- Draw visuals with CSS, SVG or Canvas so the page works with no image files; if photos would help, use clearly marked placeholders.
- Responsive from 360px to wide desktop.
- Honour prefers-reduced-motion with a calm static fallback.
- Keep animation frame-rate independent (time-based, not frame-based).
- Interactive controls must be keyboard accessible and have visible focus states.
```
