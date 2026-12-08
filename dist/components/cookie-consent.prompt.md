# Cookie Consent Card

A consent card with equal-weight choices and a preferences panel that unfolds in place. Group: Menus and overlays.

- Ready-made file: [cookie-consent.html](./cookie-consent.html)

Replace the {{PLACEHOLDERS}}, then paste this into any coding AI.

```text
Build this UI component as one self-contained HTML file with inline CSS and JavaScript, no frameworks and no external assets.

Component: "Cookie Consent Card". A consent card with equal-weight choices and a preferences panel that unfolds in place.

How it works:
A cookie consent card. It slides up from the bottom corner with two equally weighted buttons (accept all, only necessary) and a third that unfolds a preferences panel using a grid-row transition; the panel holds three role="switch" toggles, with the necessary one locked on. Saving or choosing collapses the card into a small persistent settings button that reopens it with the previous choices intact, and a live region reports what was chosen. Esc closes the preferences. The demo keeps the choice in memory only and sets no cookies, so wire the callback to a real consent store.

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
