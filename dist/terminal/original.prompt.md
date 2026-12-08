# Live Terminal

A terminal types a command, prints its output and moves to the next. Interaction: load.

- Ready-made file: [original.html](./original.html) (download it and open it in any browser)
- Preview: ![Live Terminal](../../public/thumbs/terminal.webp)

Paste the prompt below into ChatGPT, Claude, Gemini or any coding AI. Replace the {{PLACEHOLDERS}} with your own details first.

```text
Build a single, self-contained HTML file (inline CSS and JavaScript, no frameworks, no external assets) for a website hero/section.

Brand: {{BRAND NAME}}
What they offer: {{PRODUCT OR SERVICE}}
Audience: {{TARGET AUDIENCE}}
Colour palette: {{2–4 COLOURS}}
Tone of voice: {{e.g. warm, playful, premium}}

Signature motion — "Live Terminal":
A developer-tool hero with a looping terminal demo. A script holds a list of steps, each with a command and output lines. Type the command character by character with slightly random delays and a blinking block cursor, pause, print each output line with a short delay (success lines in green), then start the next step; keep only the last few steps on screen. Provide a pause/play button, expose a static transcript to screen readers instead of the live typing, and under reduced motion show the finished transcript without animation.

Requirements:
- Write real copy for this brand (headline, supporting line, call to action). No lorem ipsum.
- Draw visuals with CSS, SVG or Canvas so the page works with no image files; if photos would help, use clearly marked placeholders.
- Responsive from 360px to wide desktop.
- Honour prefers-reduced-motion with a calm static fallback.
- Keep animation frame-rate independent (time-based, not frame-based).
- Interactive controls must be keyboard accessible and have visible focus states.
```
