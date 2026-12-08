# Hold to Reveal Balance

A hidden balance whose digits roll into view while you hold the card and roll away when you let go. Group: Mobile app motion.

- Ready-made file: [hold-reveal-balance.html](./hold-reveal-balance.html)

Replace the {{PLACEHOLDERS}}, then paste this into any coding AI.

```text
Build this UI component as one self-contained HTML file with inline CSS and JavaScript, no frameworks and no external assets.

Component: "Hold to Reveal Balance". A hidden balance whose digits roll into view while you hold the card and roll away when you let go.

How it works:
A phone wallet screen with a balance card and a short list of recent payments. The balance is built from columns, one per character; each column is a vertical strip holding a dot followed by the digits 0 to 9, clipped to one line. Hidden, every strip sits on its dot. Pressing and holding the card (pointer down, or holding Space or Enter on it) moves each strip to its digit over 520ms with a 45ms stagger from left to right, and the amounts in the list go from a 7px blur to sharp. Releasing rolls everything back after a 250ms pause. The card presses in to 0.98 while held. A separate eye button toggles a pinned shown state so the balance stays visible without holding; its label and icon change to match.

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
