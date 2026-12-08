# Pull-aside Menu

Drag the whole screen to the right and it shrinks into a card, uncovering a menu that slides in behind it. Group: Mobile app motion.

- Ready-made file: [drag-side-menu.html](./drag-side-menu.html)

Replace the {{PLACEHOLDERS}}, then paste this into any coding AI.

```text
Build this UI component as one self-contained HTML file with inline CSS and JavaScript, no frameworks and no external assets.

Component: "Pull-aside Menu". Drag the whole screen to the right and it shrinks into a card, uncovering a menu that slides in behind it.

How it works:
A phone project list in front of a dark menu layer. A progress value from 0 (closed) to 1 (open) is driven by dragging the front screen horizontally (1 over 190px) or by the menu button, which springs it (stiffness 230, damping 26). The front screen translates right by 62% of its width, scales to 0.84 and gains a 26px corner radius and shadow as progress rises. Each menu item fades in and slides from 24px to the left, the nth item reaching its place slightly later than the one before, all tied to the same value so they track the finger. Releasing a drag past 0.4, or with a rightward flick, opens; otherwise it closes. While open the front screen is inert except for one covering button that closes the menu; the menu is inert while closed. Escape closes and returns focus to the menu button. Choosing a menu item marks it current, updates the heading and closes.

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
