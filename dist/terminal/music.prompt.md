# Live Terminal (Record label style)

A terminal types a command, prints its output and moves to the next. Interaction: load.

- Ready-made file: [music.html](./music.html) (download it and open it in any browser)
- Preview: ![Live Terminal](../../public/thumbs/terminal--music.webp)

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
