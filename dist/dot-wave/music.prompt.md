# Rolling Dot Sea (Record label style)

A field of dots rolls like water and swells under the pointer. Interaction: pointer.

- Ready-made file: [music.html](./music.html) (download it and open it in any browser)
- Preview: ![Rolling Dot Sea](../../public/thumbs/dot-wave--music.webp)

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

Signature motion — "Rolling Dot Sea":
A canvas hero background made of a grid of dots about 26px apart. Each dot's radius comes from two sine waves travelling diagonally at different speeds plus a Gaussian bump around the smoothed pointer position; bigger dots are drawn in the accent colour, smaller ones in a faint neutral. Fade the field out towards the top with a mask so the headline stays readable. Time-based animation, device-pixel-ratio aware, paused when hidden, and a single still frame under reduced motion.

Requirements:
- Write real copy for this brand (headline, supporting line, call to action). No lorem ipsum.
- Draw visuals with CSS, SVG or Canvas so the page works with no image files; if photos would help, use clearly marked placeholders.
- Responsive from 360px to wide desktop.
- Honour prefers-reduced-motion with a calm static fallback.
- Keep animation frame-rate independent (time-based, not frame-based).
- Interactive controls must be keyboard accessible and have visible focus states.
```
