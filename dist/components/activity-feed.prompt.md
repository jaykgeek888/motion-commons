# Activity Feed

A timeline of recent events where new entries push in at the top. Group: Data and feedback.

- Ready-made file: [activity-feed.html](./activity-feed.html)

Replace the {{PLACEHOLDERS}}, then paste this into any coding AI.

```text
Build this UI component as one self-contained HTML file with inline CSS and JavaScript, no frameworks and no external assets.

Component: "Activity Feed". A timeline of recent events where new entries push in at the top.

How it works:
An activity timeline. Entries render as a list with a round icon marker joined by a thin connector, a sentence with the actor in bold and a relative time in a time element. Adding an entry inserts it at the top inside a grid wrapper that animates from 0fr to 1fr, so the rest of the list is pushed down smoothly, and the new entry carries a tinted background that fades after two seconds. Relative times ("just now", "3 min ago") are recomputed every 30 seconds from stored timestamps. The list is a polite live region so additions are announced, and a button simulates an incoming event.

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
