# Sliding Puzzle

Eight tiles of the hero picture slide around a gap until it is whole. Interaction: click.

- Ready-made file: [original.html](./original.html) (download it and open it in any browser)
- Preview: ![Sliding Puzzle](../../public/thumbs/slide-puzzle.webp)

Paste the prompt below into ChatGPT, Claude, Gemini or any coding AI. Replace the {{PLACEHOLDERS}} with your own details first.

```text
Build a single, self-contained HTML file (inline CSS and JavaScript, no frameworks, no external assets) for a website hero/section.

Brand: {{BRAND NAME}}
What they offer: {{PRODUCT OR SERVICE}}
Audience: {{TARGET AUDIENCE}}
Colour palette: {{2–4 COLOURS}}
Tone of voice: {{e.g. warm, playful, premium}}

Signature motion — "Sliding Puzzle":
A 3×3 board of button tiles that share one background image at different positions. A tile next to the gap slides into it. Shuffle makes legal random moves so it is always solvable; until someone plays, it solves itself by replaying those moves backwards, then shuffles again.

Requirements:
- Write real copy for this brand (headline, supporting line, call to action). No lorem ipsum.
- Draw visuals with CSS, SVG or Canvas so the page works with no image files; if photos would help, use clearly marked placeholders.
- Responsive from 360px to wide desktop.
- Honour prefers-reduced-motion with a calm static fallback.
- Keep animation frame-rate independent (time-based, not frame-based).
- Interactive controls must be keyboard accessible and have visible focus states.
```
