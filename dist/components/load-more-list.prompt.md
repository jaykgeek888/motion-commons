# Load More List

New rows arrive as you reach the end, with placeholders while they load. Group: Data and feedback.

- Ready-made file: [load-more-list.html](./load-more-list.html)

Replace the {{PLACEHOLDERS}}, then paste this into any coding AI.

```text
Build this UI component as one self-contained HTML file with inline CSS and JavaScript, no frameworks and no external assets.

Component: "Load More List". New rows arrive as you reach the end, with placeholders while they load.

How it works:
An infinite list with a manual fallback. A sentinel element after the list is watched by an IntersectionObserver with a 300px bottom margin; when it appears and no request is in flight, append three skeleton rows with a shimmer, fetch the next page (simulated delay), then replace the skeletons with real rows that fade and rise in with a stagger. Also render a "Load more" button that does the same, for users who prefer it or when observers are unavailable. Announce "8 more results loaded" in a live region, keep focus where it was, stop after the last page with an end message, and show a retry row if a page fails.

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
