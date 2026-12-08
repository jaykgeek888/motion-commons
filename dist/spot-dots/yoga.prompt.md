# Dot Spotlight (Yoga studio style)

A field of dots that swell and brighten around the pointer, with a slow wave when idle. Interaction: pointer.

- Ready-made file: [yoga.html](./yoga.html) (download it and open it in any browser)
- Preview: ![Dot Spotlight](../../public/thumbs/spot-dots--yoga.webp)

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

Signature motion — "Dot Spotlight":
A hero background drawn on a single canvas. Dots sit on a regular grid sized for the device pixel ratio; each frame every dot gets a strength from its distance to an eased pointer position plus a slow diagonal sine wave, and that strength sets its radius and blends its colour from muted to accent. The pointer position eases toward the real one so the spotlight trails slightly, and fades out when the pointer leaves. The loop pauses when the tab is hidden or the hero is off-screen, and with reduced motion it draws one static frame. The headline and button sit above in normal HTML.

Requirements:
- Write real copy for this brand (headline, supporting line, call to action). No lorem ipsum.
- Draw visuals with CSS, SVG or Canvas so the page works with no image files; if photos would help, use clearly marked placeholders.
- Responsive from 360px to wide desktop.
- Honour prefers-reduced-motion with a calm static fallback.
- Keep animation frame-rate independent (time-based, not frame-based).
- Interactive controls must be keyboard accessible and have visible focus states.
```
