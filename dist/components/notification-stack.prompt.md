# Notification Stack

A pile of notifications that fans open into a list, and each one can be flicked away. Group: Mobile app motion.

- Ready-made file: [notification-stack.html](./notification-stack.html)

Replace the {{PLACEHOLDERS}}, then paste this into any coding AI.

```text
Build this UI component as one self-contained HTML file with inline CSS and JavaScript, no frameworks and no external assets.

Component: "Notification Stack". A pile of notifications that fans open into a list, and each one can be flicked away.

How it works:
A phone lock screen with a stack of notification cards. Collapsed: every card sits at the same top position, each one behind scaled down by 5 percent and shifted 9px lower, cards beyond the third hidden, with a count label. Tapping the stack expands it: each card moves to its own row (its measured height plus a 8px gap) with a 40ms stagger and the scale returns to 1. Expanded cards can be dragged horizontally; past 90px or with a fast flick they fly off and are removed, and the remaining cards re-flow. Collapse with the Show less button or Escape. Each card also has a small dismiss button for keyboard users. When none are left an empty line shows with a Restore button.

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
