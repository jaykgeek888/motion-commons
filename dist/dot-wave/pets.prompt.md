# Rolling Dot Sea (Pet supplies style)

A field of dots rolls like water and swells under the pointer. Interaction: pointer.

- Ready-made file: [pets.html](./pets.html) (download it and open it in any browser)
- Preview: ![Rolling Dot Sea](../../public/thumbs/dot-wave--pets.webp)

Paste the prompt below into ChatGPT, Claude, Gemini or any coding AI. It is pre-filled for the fictional brand in this style: swap in your own details.

```text
Build a single, self-contained HTML file (inline CSS and JavaScript, no frameworks, no external assets) for a website hero/section.

Brand: Good Boy Supply
What they offer: Vet-approved food, chew-proof toys and treats made in our own kitchen.
Audience: Treats, toys and good food
Colour palette: #fff4e3, #2b2118, #f26b3a, #3a8dde
Tone of voice: pet supplies, warm and friendly

Visual style (from the "Pet supplies" variant; adapt freely):
- Typography: rounded sans-serif display headings, weight 800; system font stacks only.
- Light background #fff4e3, text #2b2118, accents #f26b3a and #3a8dde.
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
