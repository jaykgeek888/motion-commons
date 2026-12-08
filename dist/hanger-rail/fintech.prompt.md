# Swinging Rail (Fintech app style)

Scroll slides a rail of products that swing with momentum. Interaction: scroll.

- Ready-made file: [fintech.html](./fintech.html) (download it and open it in any browser)
- Preview: ![Swinging Rail](../../public/thumbs/hanger-rail--fintech.webp)

Paste the prompt below into ChatGPT, Claude, Gemini or any coding AI. It is pre-filled for the fictional brand in this style: swap in your own details.

```text
Build a single, self-contained HTML file (inline CSS and JavaScript, no frameworks, no external assets) for a website hero/section.

Brand: Pocketful
What they offer: Pocketful splits every payment into tax, savings and spending the moment it lands.
Audience: Banking for freelancers
Colour palette: #f2f5ef, #0f1f17, #13b26b, #3954ff
Tone of voice: fintech app, warm and friendly

Visual style (from the "Fintech app" variant; adapt freely):
- Typography: sans-serif display headings, weight 700; system font stacks only.
- Light background #f2f5ef, text #0f1f17, accents #13b26b and #3954ff.
- Illustrations: flat inline SVG icons with thick dark outlines on soft tinted square boards (dots, stripes or an arch behind), one per product.

Signature motion — "Swinging Rail":
Turn vertical scroll into horizontal movement of a pinned rail of hanging products (SVG). Compute the rail's acceleration each frame and feed it into a damped pendulum per item, so faster scrolling makes the products swing more, each with slightly different stiffness. Show name and price tags under each.

Requirements:
- Write real copy for this brand (headline, supporting line, call to action). No lorem ipsum.
- Draw visuals with CSS, SVG or Canvas so the page works with no image files; if photos would help, use clearly marked placeholders.
- Responsive from 360px to wide desktop.
- Honour prefers-reduced-motion with a calm static fallback.
- Keep animation frame-rate independent (time-based, not frame-based).
- Interactive controls must be keyboard accessible and have visible focus states.
```
