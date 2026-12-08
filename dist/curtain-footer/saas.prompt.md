# Curtain Footer (SaaS startup style)

The page lifts like a curtain to reveal a giant footer. Interaction: scroll.

- Ready-made file: [saas.html](./saas.html) (download it and open it in any browser)
- Preview: ![Curtain Footer](../../public/thumbs/curtain-footer--saas.webp)

Paste the prompt below into ChatGPT, Claude, Gemini or any coding AI. It is pre-filled for the fictional brand in this style: swap in your own details.

```text
Build a single, self-contained HTML file (inline CSS and JavaScript, no frameworks, no external assets) for a website hero/section.

Brand: Lumora
What they offer: Lumora turns raw events into answers your whole team can read, without a data engineer.
Audience: Product analytics for small teams
Colour palette: #0b0d1a, #eef0ff, #7c6bff, #3ee0c4
Tone of voice: saas startup, bold and moody

Visual style (from the "SaaS startup" variant; adapt freely):
- Typography: sans-serif display headings, weight 650; system font stacks only.
- Dark background #0b0d1a, text #eef0ff, accents #7c6bff and #3ee0c4.
- Illustrations: flat inline SVG icons with thick dark outlines on soft tinted square boards (dots, stripes or an arch behind), one per product.

Signature motion — "Curtain Footer":
Keep the footer fixed behind the main content, which has a rounded bottom and shadow and is followed by a transparent spacer. As the user reaches the end, the content scrolls away to reveal the footer, whose giant brand word rises in letter by letter in step with scroll.

Requirements:
- Write real copy for this brand (headline, supporting line, call to action). No lorem ipsum.
- Draw visuals with CSS, SVG or Canvas so the page works with no image files; if photos would help, use clearly marked placeholders.
- Responsive from 360px to wide desktop.
- Honour prefers-reduced-motion with a calm static fallback.
- Keep animation frame-rate independent (time-based, not frame-based).
- Interactive controls must be keyboard accessible and have visible focus states.
```
