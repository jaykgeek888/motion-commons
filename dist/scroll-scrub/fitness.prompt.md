# Scroll-Scrubbed Product (Fitness gym style)

A product turns and its story changes as you scroll. Interaction: scroll.

- Ready-made file: [fitness.html](./fitness.html) (download it and open it in any browser)
- Preview: ![Scroll-Scrubbed Product](../../public/thumbs/scroll-scrub--fitness.webp)

Paste the prompt below into ChatGPT, Claude, Gemini or any coding AI. It is pre-filled for the fictional brand in this style: swap in your own details.

```text
Build a single, self-contained HTML file (inline CSS and JavaScript, no frameworks, no external assets) for a website hero/section.

Brand: Northside Strength
What they offer: Coached small-group training, open floor and recovery in one honest warehouse gym.
Audience: Strength gym · open 5am–11pm
Colour palette: #0e0f10, #f2f2ee, #d4ff3a, #ff4d2e
Tone of voice: fitness gym, bold and moody

Visual style (from the "Fitness gym" variant; adapt freely):
- Typography: uppercase, condensed sans-serif display headings, weight 800; system font stacks only.
- Dark background #0e0f10, text #f2f2ee, accents #d4ff3a and #ff4d2e.
- Illustrations: flat inline SVG icons with thick dark outlines on soft tinted square boards (dots, stripes or an arch behind), one per product.

Signature motion — "Scroll-Scrubbed Product":
Pin a full-screen stage with position:sticky inside a 400vh scroll track. Map scroll progress (0–1, smoothed with frame-rate-independent exponential damping) to the hero product's rotation, tilt and lighting, drawn on Canvas 2D. Swap three headline/benefit blocks at thresholds with a fade-and-rise, shift the background colour per section, and show a thin progress bar.

Requirements:
- Write real copy for this brand (headline, supporting line, call to action). No lorem ipsum.
- Draw visuals with CSS, SVG or Canvas so the page works with no image files; if photos would help, use clearly marked placeholders.
- Responsive from 360px to wide desktop.
- Honour prefers-reduced-motion with a calm static fallback.
- Keep animation frame-rate independent (time-based, not frame-based).
- Interactive controls must be keyboard accessible and have visible focus states.
```
