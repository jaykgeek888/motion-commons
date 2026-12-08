# Live Terminal (Real estate style)

A terminal types a command, prints its output and moves to the next. Interaction: load.

- Ready-made file: [realestate.html](./realestate.html) (download it and open it in any browser)
- Preview: ![Live Terminal](../../public/thumbs/terminal--realestate.webp)

Paste the prompt below into ChatGPT, Claude, Gemini or any coding AI. It is pre-filled for the fictional brand in this style: swap in your own details.

```text
Build a single, self-contained HTML file (inline CSS and JavaScript, no frameworks, no external assets) for a website hero/section.

Brand: Hearthline Homes
What they offer: Local agents, honest valuations and a fixed fee whether your home sells in a week or a season.
Audience: Independent estate agents
Colour palette: #f4f1ea, #1d2b2a, #1f6f5c, #d9a441
Tone of voice: real estate, warm and friendly

Visual style (from the "Real estate" variant; adapt freely):
- Typography: serif display headings, weight 600; system font stacks only.
- Light background #f4f1ea, text #1d2b2a, accents #1f6f5c and #d9a441.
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
