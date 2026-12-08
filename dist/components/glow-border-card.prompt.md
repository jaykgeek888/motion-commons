# Running Border Card

A dark card with a band of light that travels round its edge and a glow that follows the pointer. Group: Cards and galleries.

- Ready-made file: [glow-border-card.html](./glow-border-card.html)

Replace the {{PLACEHOLDERS}}, then paste this into any coding AI.

```text
Build this UI component as one self-contained HTML file with inline CSS and JavaScript, no frameworks and no external assets.

Component: "Running Border Card". A dark card with a band of light that travels round its edge and a glow that follows the pointer.

How it works:
A card with an animated gradient border and a pointer-tracked glow. The border is a conic gradient on a pseudo-element behind the card, masked to the border ring and rotated by animating a registered custom property (@property --turn) so the highlight travels around the edge; browsers without @property show a static gradient border. Pointer movement sets two custom properties that position a radial highlight on the surface, which fades in on hover. Three cards show the effect in different accent colours, and the middle card is marked as featured. Reduced motion stops the border and leaves the glow.

Make it mine:
- Brand or product: {{BRAND NAME}}
- Colours: {{2–4 COLOURS}}
- Where it goes: {{e.g. the top of my pricing page}}
- Write real labels and copy for this brand. No lorem ipsum.

Requirements:
- Put the colours in CSS custom properties at the top so they are easy to change.
- Responsive from 360px wide to a large desktop.
- Keyboard accessible with visible focus states; use real buttons, links and inputs.
- Honour prefers-reduced-motion with a calm static version.
- Time-based animation (not frame-based), and no layout shift when it starts.
```
