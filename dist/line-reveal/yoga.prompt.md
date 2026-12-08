# Line by Line Opener (Yoga studio style)

The headline rises line by line while a picture panel wipes open. Interaction: load.

- Ready-made file: [yoga.html](./yoga.html) (download it and open it in any browser)
- Preview: ![Line by Line Opener](../../public/thumbs/line-reveal--yoga.webp)

Paste the prompt below into ChatGPT, Claude, Gemini or any coding AI. It is pre-filled for the fictional brand in this style: swap in your own details.

```text
Build a single, self-contained HTML file (inline CSS and JavaScript, no frameworks, no external assets) for a website hero/section.

Brand: Still Studio
What they offer: Small heated and unheated classes in a sunlit room above the market, every day from 6am.
Audience: Yoga & breathwork
Colour palette: #eef0e8, #2d3328, #9a8bc4, #d49a6a
Tone of voice: yoga studio, warm and friendly

Visual style (from the "Yoga studio" variant; adapt freely):
- Typography: serif display headings, weight 400; system font stacks only.
- Light background #eef0e8, text #2d3328, accents #9a8bc4 and #d49a6a.
- Illustrations: flat inline SVG icons with thick dark outlines on soft tinted square boards (dots, stripes or an arch behind), one per product.

Signature motion — "Line by Line Opener":
A hero with one orchestrated entrance. The headline is split into lines, each wrapped in an overflow-hidden mask; the inner spans translate from 110% to 0 with an 110ms stagger and a strong ease-out. After the last line, the paragraph and buttons fade up, and the art panel on the right is revealed with an animated clip-path inset while its contents scale down from 1.2. Trigger by adding one class after first paint, include a "Replay" button, and show everything immediately under reduced motion.

Requirements:
- Write real copy for this brand (headline, supporting line, call to action). No lorem ipsum.
- Draw visuals with CSS, SVG or Canvas so the page works with no image files; if photos would help, use clearly marked placeholders.
- Responsive from 360px to wide desktop.
- Honour prefers-reduced-motion with a calm static fallback.
- Keep animation frame-rate independent (time-based, not frame-based).
- Interactive controls must be keyboard accessible and have visible focus states.
```
