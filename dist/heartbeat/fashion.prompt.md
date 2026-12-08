# Heartbeat Monitor (Fashion label style)

A monitor trace sweeps across the hero; pick a pace to change the beat. Interaction: click.

- Ready-made file: [fashion.html](./fashion.html) (download it and open it in any browser)
- Preview: ![Heartbeat Monitor](../../public/thumbs/heartbeat--fashion.webp)

Paste the prompt below into ChatGPT, Claude, Gemini or any coding AI. It is pre-filled for the fictional brand in this style: swap in your own details.

```text
Build a single, self-contained HTML file (inline CSS and JavaScript, no frameworks, no external assets) for a website hero/section.

Brand: Atelier Nove
What they offer: Small runs of tailored pieces cut in Porto from deadstock wool and Italian linen.
Audience: Autumn / Winter collection
Colour palette: #f3efe9, #141212, #b5413a, #2f3b5c
Tone of voice: fashion label, warm and friendly

Visual style (from the "Fashion label" variant; adapt freely):
- Typography: serif display headings, weight 400; system font stacks only.
- Light background #f3efe9, text #141212, accents #b5413a and #2f3b5c.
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
