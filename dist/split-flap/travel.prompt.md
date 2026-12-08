# Split-Flap Board (Travel agency style)

A departure board flips letter by letter through destinations. Interaction: load.

- Ready-made file: [travel.html](./travel.html) (download it and open it in any browser)
- Preview: ![Split-Flap Board](../../public/thumbs/split-flap--travel.webp)

Paste the prompt below into ChatGPT, Claude, Gemini or any coding AI. It is pre-filled for the fictional brand in this style: swap in your own details.

```text
Build a single, self-contained HTML file (inline CSS and JavaScript, no frameworks, no external assets) for a website hero/section.

Brand: Far Shore Trips
What they offer: Hand-planned trips for groups of twelve, with local guides who actually live there.
Audience: Small-group adventures
Colour palette: #fff6ea, #13304a, #ff7a45, #1fa3a3
Tone of voice: travel agency, warm and friendly

Visual style (from the "Travel agency" variant; adapt freely):
- Typography: sans-serif display headings, weight 800; system font stacks only.
- Light background #fff6ea, text #13304a, accents #ff7a45 and #1fa3a3.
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
