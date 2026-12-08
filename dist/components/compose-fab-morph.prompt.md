# Compose Button Morph

The round add button swells into a full writing screen, then folds back. Group: Mobile app motion.

- Ready-made file: [compose-fab-morph.html](./compose-fab-morph.html)

Replace the {{PLACEHOLDERS}}, then paste this into any coding AI.

```text
Build this UI component as one self-contained HTML file with inline CSS and JavaScript, no frameworks and no external assets.

Component: "Compose Button Morph". The round add button swells into a full writing screen, then folds back.

How it works:
A phone notes list with a round floating action button at the bottom right. Pressing it shows a compose layer that animates from the button rectangle (56px circle, accent colour) to the full screen (corner radius 0, paper colour) in about 460ms with a strong ease-out, while the plus icon rotates 45 degrees and fades. The title field and textarea fade in after 200ms and the textarea takes focus. Cancel or Escape reverses the animation back into the button. Save does the same, then prepends the note to the list with a pop (scale 0.9 to 1, fade). Empty notes are not saved. Focus returns to the button on close.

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
