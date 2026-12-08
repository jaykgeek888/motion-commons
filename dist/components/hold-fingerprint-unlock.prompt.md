# Hold to Unlock

Keep a finger on the print: a ring fills, the ridges light up, and the lock opens into the vault. Group: Mobile app motion.

- Ready-made file: [hold-fingerprint-unlock.html](./hold-fingerprint-unlock.html)

Replace the {{PLACEHOLDERS}}, then paste this into any coding AI.

```text
Build this UI component as one self-contained HTML file with inline CSS and JavaScript, no frameworks and no external assets.

Component: "Hold to Unlock". Keep a finger on the print: a ring fills, the ridges light up, and the lock opens into the vault.

How it works:
A phone lock screen for a document vault with a round fingerprint pad. While the pad is pressed (pointer held, or Space or Enter held) a progress value rises from 0 to 1 over 1.1 seconds; when released early it falls back at twice that speed. The value drives a ring around the pad (stroke-dashoffset) and reveals five fingerprint ridge paths in turn, each drawn with its own dash offset over its fifth of the progress. At 1 the state becomes unlocked: the ridges fade, a tick scales in on a spring curve, the pad sends out one expanding ring, and 450ms later the lock layer fades and slides up to show a list of documents that rise in with a 60ms stagger. A Lock button returns to the start. With reduced motion a single press unlocks at once.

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
