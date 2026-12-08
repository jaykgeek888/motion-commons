# Heartbeat Monitor (Indie game style)

A monitor trace sweeps across the hero; pick a pace to change the beat. Interaction: click.

- Ready-made file: [gaming.html](./gaming.html) (download it and open it in any browser)
- Preview: ![Heartbeat Monitor](../../public/thumbs/heartbeat--gaming.webp)

Paste the prompt below into ChatGPT, Claude, Gemini or any coding AI. It is pre-filled for the fictional brand in this style: swap in your own details.

```text
Build a single, self-contained HTML file (inline CSS and JavaScript, no frameworks, no external assets) for a website hero/section.

Brand: Pixel Forge
What they offer: A hand-drawn co-op roguelike for up to four friends. Out now on PC and consoles.
Audience: An indie co-op adventure
Colour palette: #0d0b1e, #f4f0ff, #38f2b1, #ff4fd8
Tone of voice: indie game, bold and moody

Visual style (from the "Indie game" variant; adapt freely):
- Typography: uppercase, monospace display headings, weight 800; system font stacks only.
- Dark background #0d0b1e, text #f4f0ff, accents #38f2b1 and #ff4fd8.
- Illustrations: flat inline SVG icons with thick dark outlines on soft tinted square boards (dots, stripes or an arch behind), one per product.

Signature motion — "Heartbeat Monitor":
Full-screen Canvas behind the hero with a faint grid. A cursor sweeps left to right writing an ECG trace into a ring buffer (P wave, QRS spike, T wave from summed Gaussians, plus tiny noise), leaving a short gap ahead of the cursor like a hospital monitor. A big BPM readout eases towards the chosen pace (Rest, Warm-up, Sprint) and a heart icon pulses on every beat.

Requirements:
- Write real copy for this brand (headline, supporting line, call to action). No lorem ipsum.
- Draw visuals with CSS, SVG or Canvas so the page works with no image files; if photos would help, use clearly marked placeholders.
- Responsive from 360px to wide desktop.
- Honour prefers-reduced-motion with a calm static fallback.
- Keep animation frame-rate independent (time-based, not frame-based).
- Interactive controls must be keyboard accessible and have visible focus states.
```
