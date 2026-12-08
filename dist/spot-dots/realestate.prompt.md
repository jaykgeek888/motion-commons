# Dot Spotlight (Real estate style)

A field of dots that swell and brighten around the pointer, with a slow wave when idle. Interaction: pointer.

- Ready-made file: [realestate.html](./realestate.html) (download it and open it in any browser)
- Preview: ![Dot Spotlight](../../public/thumbs/spot-dots--realestate.webp)

Paste the prompt below into ChatGPT, Claude, Gemini or any coding AI. It is pre-filled for the fictional brand in this style: swap in your own details.

```text
Build a single, self-contained HTML file (inline CSS and JavaScript, no frameworks, no external assets) for a website hero/section.

Brand: Hearthline Homes
What they offer: Local agents, honest valuations and a fixed fee whether your home sells in a week or a season.
Audience: Independent estate agents
Colour palette: #f4f1ea, #1d2b2a, #1f6f5c, #d9a441
Tone of voice: real estate, warm and friendly

Visual style (from the "Real estate" variant; adapt freely):
- Typography: serif display headings, weight 600; system font stacks only.
- Light background #f4f1ea, text #1d2b2a, accents #1f6f5c and #d9a441.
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
