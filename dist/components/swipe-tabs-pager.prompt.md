# Swipe Tabs Pager

Pages you drag sideways, with a tab marker that stretches as it travels. Group: Mobile app motion.

- Ready-made file: [swipe-tabs-pager.html](./swipe-tabs-pager.html)

Replace the {{PLACEHOLDERS}}, then paste this into any coding AI.

```text
Build this UI component as one self-contained HTML file with inline CSS and JavaScript, no frameworks and no external assets.

Component: "Swipe Tabs Pager". Pages you drag sideways, with a tab marker that stretches as it travels.

How it works:
A phone screen with four tabs and four side-by-side pages. A single progress value (0 to 3) positions the page strip and the tab marker. Horizontal drags move the strip 1:1 (with 0.35 resistance past the first and last page) and update the marker: its left edge interpolates between tab positions, and its width is the interpolated tab width plus up to 26px extra at the halfway point. On release the value animates to the nearest page, or the next page in the direction of a fast flick (over 0.5px per ms), with a spring. Tab labels crossfade colour by distance from the value. Tabs form a tablist with arrow-key support and the pages are tabpanels.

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
