# Reaction Bar

Emoji reactions under a message: tap to add yours, tap again to take it back. Group: Buttons and inputs.

- Ready-made file: [reaction-bar.html](./reaction-bar.html)

Replace the {{PLACEHOLDERS}}, then paste this into any coding AI.

```text
Build this UI component as one self-contained HTML file with inline CSS and JavaScript, no frameworks and no external assets.

Component: "Reaction Bar". Emoji reactions under a message: tap to add yours, tap again to take it back.

How it works:
An emoji reaction bar. Each reaction is a toggle button with aria-pressed showing an emoji and a count; pressing adds or removes your reaction, rolling the number vertically to its new value, bouncing the emoji and tinting the pill with a full outline. A plus button opens a small tray of further emoji anchored above it; choosing one adds a new pill with a pop, or toggles the existing pill if it is already there, and pills whose count reaches zero shrink away. Esc and outside clicks close the tray. Every button has a spoken label with the emoji name and count.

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
