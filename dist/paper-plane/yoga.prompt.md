# Paper Plane Flight (Yoga studio style)

Scroll flies a paper plane along a looping route past each step. Interaction: scroll.

- Ready-made file: [yoga.html](./yoga.html) (download it and open it in any browser)
- Preview: ![Paper Plane Flight](../../public/thumbs/paper-plane--yoga.webp)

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

Signature motion — "Paper Plane Flight":
Pin a full-screen SVG in a 260vh scroll track. A looping cubic path crosses the screen past soft clouds; scroll progress places a paper plane on it with getPointAtLength and rotates it to the path tangent. A dotted trail is revealed behind it with a mask whose dash grows with progress, and five labelled stops light up as the plane passes them.

Requirements:
- Write real copy for this brand (headline, supporting line, call to action). No lorem ipsum.
- Draw visuals with CSS, SVG or Canvas so the page works with no image files; if photos would help, use clearly marked placeholders.
- Responsive from 360px to wide desktop.
- Honour prefers-reduced-motion with a calm static fallback.
- Keep animation frame-rate independent (time-based, not frame-based).
- Interactive controls must be keyboard accessible and have visible focus states.
```
