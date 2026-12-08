# Falling Glyphs (Kids learning style)

Columns of characters fall behind the headline, brightest at the leading edge. Interaction: load.

- Ready-made file: [education.html](./education.html) (download it and open it in any browser)
- Preview: ![Falling Glyphs](../../public/thumbs/glyph-rain--education.webp)

Paste the prompt below into ChatGPT, Claude, Gemini or any coding AI. It is pre-filled for the fictional brand in this style: swap in your own details.

```text
Build a single, self-contained HTML file (inline CSS and JavaScript, no frameworks, no external assets) for a website hero/section.

Brand: Brightpath
What they offer: Hands-on coding, science and reading clubs taught by real teachers in small groups.
Audience: After-school clubs for ages 6–12
Colour palette: #fffbea, #1f2340, #ff6b4a, #4b7bff
Tone of voice: kids learning, warm and friendly

Visual style (from the "Kids learning" variant; adapt freely):
- Typography: rounded sans-serif display headings, weight 800; system font stacks only.
- Light background #fffbea, text #1f2340, accents #ff6b4a and #4b7bff.
- Illustrations: flat inline SVG icons with thick dark outlines on soft tinted square boards (dots, stripes or an arch behind), one per product.

Signature motion — "Falling Glyphs":
A canvas hero with falling character streams. Divide the width into columns about 18px wide; each column has a head position and speed. On a fixed step (about 20 times a second, accumulated from real time), draw a translucent background rectangle over the whole canvas to fade earlier glyphs, then draw one new random glyph per column at its head (bright mint), and advance the head; when a head passes the bottom, restart it at a random delay. Use a character set of digits, Latin letters and symbols. A radial vignette keeps the centred copy readable. One still frame under reduced motion.

Requirements:
- Write real copy for this brand (headline, supporting line, call to action). No lorem ipsum.
- Draw visuals with CSS, SVG or Canvas so the page works with no image files; if photos would help, use clearly marked placeholders.
- Responsive from 360px to wide desktop.
- Honour prefers-reduced-motion with a calm static fallback.
- Keep animation frame-rate independent (time-based, not frame-based).
- Interactive controls must be keyboard accessible and have visible focus states.
```
