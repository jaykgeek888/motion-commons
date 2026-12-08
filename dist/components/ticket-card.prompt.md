# Tear-off Ticket

An event ticket with a perforated stub that tears off when it is checked in. Group: Cards and galleries.

- Ready-made file: [ticket-card.html](./ticket-card.html)

Replace the {{PLACEHOLDERS}}, then paste this into any coding AI.

```text
Build this UI component as one self-contained HTML file with inline CSS and JavaScript, no frameworks and no external assets.

Component: "Tear-off Ticket". An event ticket with a perforated stub that tears off when it is checked in.

How it works:
An event ticket card. The ticket is two panels joined at a perforation drawn with a dashed line and two circular notches cut by radial-gradient masks. The main panel shows event, date, seat and holder; the stub shows a decorative matrix generated deterministically from the ticket number (it is not a scannable code). A check-in button tears the stub: it rotates around the top of the tear line, falls and fades, while an "Admitted" stamp scales onto the main panel and a live region confirms. A reset button restores the stub. Stacked vertically on narrow screens, where the stub tears downward.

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
