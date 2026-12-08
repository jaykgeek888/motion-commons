# Outline Word Rows (Record label style)

Rows of giant outlined words slide past in opposite directions. Interaction: load.

- Ready-made file: [music.html](./music.html) (download it and open it in any browser)
- Preview: ![Outline Word Rows](../../public/thumbs/outline-marquee--music.webp)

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

Signature motion — "Outline Word Rows":
A typographic hero. Three rows of huge words repeat end to end and translate horizontally in alternating directions; each row holds two identical halves so moving by half its width loops seamlessly. Words alternate between an outline (transparent fill with text-stroke) and a solid accent fill. Drive the offset from a time-based loop whose speed is boosted by recent scroll velocity and decays back. The rows are aria-hidden; the centred card carries the real heading and a button. Rows stand still under reduced motion.

Requirements:
- Write real copy for this brand (headline, supporting line, call to action). No lorem ipsum.
- Draw visuals with CSS, SVG or Canvas so the page works with no image files; if photos would help, use clearly marked placeholders.
- Responsive from 360px to wide desktop.
- Honour prefers-reduced-motion with a calm static fallback.
- Keep animation frame-rate independent (time-based, not frame-based).
- Interactive controls must be keyboard accessible and have visible focus states.
```
