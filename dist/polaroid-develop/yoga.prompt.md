# Developing Snapshots (Yoga studio style)

Instant photos drop onto a table and develop into colour. Interaction: click.

- Ready-made file: [yoga.html](./yoga.html) (download it and open it in any browser)
- Preview: ![Developing Snapshots](../../public/thumbs/polaroid-develop--yoga.webp)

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

Signature motion — "Developing Snapshots":
Drop four instant-photo cards onto a table one after another with a springy ease and slight rotations. Each photo starts murky (sepia, dark, low contrast, blurred) and develops to full colour over ~4.5 s via a CSS filter transition. Clicking a photo shakes it, restarts its development and brings it to the top of the pile. Handwritten captions use the product names.

Requirements:
- Write real copy for this brand (headline, supporting line, call to action). No lorem ipsum.
- Draw visuals with CSS, SVG or Canvas so the page works with no image files; if photos would help, use clearly marked placeholders.
- Responsive from 360px to wide desktop.
- Honour prefers-reduced-motion with a calm static fallback.
- Keep animation frame-rate independent (time-based, not frame-based).
- Interactive controls must be keyboard accessible and have visible focus states.
```
