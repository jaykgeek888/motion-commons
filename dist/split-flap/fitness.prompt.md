# Split-Flap Board (Fitness gym style)

A departure board flips letter by letter through destinations. Interaction: load.

- Ready-made file: [fitness.html](./fitness.html) (download it and open it in any browser)
- Preview: ![Split-Flap Board](../../public/thumbs/split-flap--fitness.webp)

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

Signature motion — "Split-Flap Board":
Build a departure board of character cells (16 columns × 5 rows). Each cell has a top and bottom half; when its target changes it steps one character at a time through a fixed alphabet every ~70 ms, and each step drops a top flap with a quick rotateX(-90deg) animation. Rows show the brand's destinations or products plus a time; every few seconds the list shifts by one and the clock advances. Under reduced motion cells jump straight to their target.

Requirements:
- Write real copy for this brand (headline, supporting line, call to action). No lorem ipsum.
- Draw visuals with CSS, SVG or Canvas so the page works with no image files; if photos would help, use clearly marked placeholders.
- Responsive from 360px to wide desktop.
- Honour prefers-reduced-motion with a calm static fallback.
- Keep animation frame-rate independent (time-based, not frame-based).
- Interactive controls must be keyboard accessible and have visible focus states.
```
