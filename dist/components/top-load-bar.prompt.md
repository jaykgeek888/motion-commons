# Page Loading Bar

A thin bar creeps across the top while a page loads, then snaps to the end. Group: Data and feedback.

- Ready-made file: [top-load-bar.html](./top-load-bar.html)

Replace the {{PLACEHOLDERS}}, then paste this into any coding AI.

```text
Build this UI component as one self-contained HTML file with inline CSS and JavaScript, no frameworks and no external assets.

Component: "Page Loading Bar". A thin bar creeps across the top while a page loads, then snaps to the end.

How it works:
A top-of-page loading indicator for client-side navigation. Expose three functions: start, set and done. start shows the bar at 8% and begins a trickle that adds a shrinking random amount every 300ms, never passing 94%. done jumps to 100%, waits for the transition, then fades the bar out and resets it. The leading edge has a soft glow. Demo it with links that load fake pages after a random 0.6 to 2.4 second delay, cancelling the previous load if another link is clicked. Mark the main region aria-busy while loading and announce the new page title.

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
