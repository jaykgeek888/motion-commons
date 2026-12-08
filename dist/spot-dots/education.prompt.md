# Dot Spotlight (Kids learning style)

A field of dots that swell and brighten around the pointer, with a slow wave when idle. Interaction: pointer.

- Ready-made file: [education.html](./education.html) (download it and open it in any browser)
- Preview: ![Dot Spotlight](../../public/thumbs/spot-dots--education.webp)

Paste the prompt below into ChatGPT, Claude, Gemini or any coding AI. It is pre-filled for the fictional brand in this style: swap in your own details.

```text
Build a single, self-contained HTML file (inline CSS and JavaScript, no frameworks, no external assets) for a website hero/section.

Brand: Brightpath
What they offer: Hands-on coding, science and reading clubs taught by real teachers in small groups.
Audience: After-school clubs for ages 6–12
Colour palette: #fffbea, #1f2340, #ff6b4a, #4b7bff
Tone of voice: kids learning, warm and friendly

Visual style (from the "Kids learning" variant; adapt freely):
- Typography: rounded sans-serif display headings, weight 800; system font stacks only.
- Light background #fffbea, text #1f2340, accents #ff6b4a and #4b7bff.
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
