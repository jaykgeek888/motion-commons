# Scrolling Chip Rail

A row of category chips that scrolls sideways, with fading edges and arrow buttons. Group: Navigation and footers.

- Ready-made file: [chip-scroller.html](./chip-scroller.html)

Replace the {{PLACEHOLDERS}}, then paste this into any coding AI.

```text
Build this UI component as one self-contained HTML file with inline CSS and JavaScript, no frameworks and no external assets.

Component: "Scrolling Chip Rail". A row of category chips that scrolls sideways, with fading edges and arrow buttons.

How it works:
A horizontally scrollable chip navigation. The scroller uses overflow-x with scroll-snap and hidden scrollbars; a mask-image fades whichever edges still have content, controlled by two custom properties updated on scroll. Previous and next buttons scroll by about 70% of the visible width and fade out at the ends. Chips are toggle buttons (one selected); selecting one centres it with scrollIntoView and moves a tinted background to it. Arrow keys move focus between chips. Everything works without the buttons on touch devices.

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
