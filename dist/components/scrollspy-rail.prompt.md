# Scroll-spy Rail

A table of contents that follows where you are reading. Group: Navigation and footers.

- Ready-made file: [scrollspy-rail.html](./scrollspy-rail.html)

Replace the {{PLACEHOLDERS}}, then paste this into any coding AI.

```text
Build this UI component as one self-contained HTML file with inline CSS and JavaScript, no frameworks and no external assets.

Component: "Scroll-spy Rail". A table of contents that follows where you are reading.

How it works:
A sticky table of contents generated from the article sections. On scroll (throttled with requestAnimationFrame) find the last section whose top has passed 35% of the viewport, mark its link with aria-current, and slide a dot to that link with a springy transition; a line beside the list fills by scaleY to show progress through the article. Links scroll smoothly with scroll-padding. On narrow screens it becomes a floating row of dots.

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
