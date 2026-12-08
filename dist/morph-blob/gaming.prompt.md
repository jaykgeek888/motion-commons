# Shape Shifter (Indie game style)

A soft shape behind the headline slowly changes outline and colour. Interaction: load.

- Ready-made file: [gaming.html](./gaming.html) (download it and open it in any browser)
- Preview: ![Shape Shifter](../../public/thumbs/morph-blob--gaming.webp)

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

Signature motion — "Shape Shifter":
A hero with a single animated blob drawn as an SVG path. Place eight control points evenly around a circle; each point's radius oscillates with its own sine phase and speed. Every frame, compute the points and join them into a closed smooth path using midpoint quadratic curves, then set the path's d attribute. Fill with a two-stop gradient whose angle rotates slowly, and offset the whole shape a little towards the smoothed pointer. A second, fainter copy rotated 180 degrees adds depth. Time-based, paused when hidden, still under reduced motion.

Requirements:
- Write real copy for this brand (headline, supporting line, call to action). No lorem ipsum.
- Draw visuals with CSS, SVG or Canvas so the page works with no image files; if photos would help, use clearly marked placeholders.
- Responsive from 360px to wide desktop.
- Honour prefers-reduced-motion with a calm static fallback.
- Keep animation frame-rate independent (time-based, not frame-based).
- Interactive controls must be keyboard accessible and have visible focus states.
```
