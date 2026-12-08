# Profile Popover

Click a name and a small card pops out beside it, pointing back at what you clicked. Group: Menus and overlays.

- Ready-made file: [popover-card.html](./popover-card.html)

Replace the {{PLACEHOLDERS}}, then paste this into any coding AI.

```text
Build this UI component as one self-contained HTML file with inline CSS and JavaScript, no frameworks and no external assets.

Component: "Profile Popover". Click a name and a small card pops out beside it, pointing back at what you clicked.

How it works:
A shared profile popover built on the native popover attribute. Each person chip is a button with popovertarget; clicking fills one popover element with that person, then positions it centred under the chip, clamps it inside the viewport, flips it above when there is no room below, and moves an arrow so it still points at the chip. The browser supplies light dismiss, Esc and focus return. It fades and scales in with @starting-style and a discrete display transition, growing from the arrow. The card shows role, local time and two actions.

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
