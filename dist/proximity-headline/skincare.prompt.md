# Stretchy Letters (Skincare brand style)

Letters stretch and colour as the pointer passes. Interaction: pointer.

- Ready-made file: [skincare.html](./skincare.html) (download it and open it in any browser)
- Preview: ![Stretchy Letters](../../public/thumbs/proximity-headline--skincare.webp)

Paste the prompt below into ChatGPT, Claude, Gemini or any coding AI. It is pre-filled for the fictional brand in this style: swap in your own details.

```text
Build a single, self-contained HTML file (inline CSS and JavaScript, no frameworks, no external assets) for a website hero/section.

Brand: Dew Lab
What they offer: Five-ingredient formulas made in small batches, tested on people and never on animals.
Audience: Clean skincare, clinically tested
Colour palette: #f7f1ee, #2e2523, #e7a593, #8fb3a0
Tone of voice: skincare brand, warm and friendly

Visual style (from the "Skincare brand" variant; adapt freely):
- Typography: serif display headings, weight 400; system font stacks only.
- Light background #f7f1ee, text #2e2523, accents #e7a593 and #8fb3a0.
- Illustrations: flat inline SVG icons with thick dark outlines on soft tinted square boards (dots, stripes or an arch behind), one per product.

Signature motion — "Stretchy Letters":
A large condensed uppercase headline split into letters. Each letter has a value k from 0 to 1 based on a Gaussian of its distance from the pointer; k drives scaleY from the baseline and mixes the colour towards the accent, eased with exponential damping. When no mouse is present a slow wave of k travels along the letters instead. Keep the real sentence in aria-label and hide the letter spans from screen readers; static under reduced motion.

Requirements:
- Write real copy for this brand (headline, supporting line, call to action). No lorem ipsum.
- Draw visuals with CSS, SVG or Canvas so the page works with no image files; if photos would help, use clearly marked placeholders.
- Responsive from 360px to wide desktop.
- Honour prefers-reduced-motion with a calm static fallback.
- Keep animation frame-rate independent (time-based, not frame-based).
- Interactive controls must be keyboard accessible and have visible focus states.
```
