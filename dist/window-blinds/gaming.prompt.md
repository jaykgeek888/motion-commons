# Window Blinds (Indie game style)

Scroll tilts the blinds open, then lifts them off the view. Interaction: scroll.

- Ready-made file: [gaming.html](./gaming.html) (download it and open it in any browser)
- Preview: ![Window Blinds](../../public/thumbs/window-blinds--gaming.webp)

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

Signature motion — "Window Blinds":
A sticky window frame in a 240vh scroll track over the hero photo. Sixteen slats: the first half of the scroll scales and rotates them open; the second half translates the whole blind up while the cord grows. Copy sits on the view behind the blinds.

Requirements:
- Write real copy for this brand (headline, supporting line, call to action). No lorem ipsum.
- Draw visuals with CSS, SVG or Canvas so the page works with no image files; if photos would help, use clearly marked placeholders.
- Responsive from 360px to wide desktop.
- Honour prefers-reduced-motion with a calm static fallback.
- Keep animation frame-rate independent (time-based, not frame-based).
- Interactive controls must be keyboard accessible and have visible focus states.
```
