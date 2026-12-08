# Folding Footer

A site footer whose link columns fold into tap-to-open groups on a phone. Group: Page sections.

- Ready-made file: [columns-footer.html](./columns-footer.html)

Replace the {{PLACEHOLDERS}}, then paste this into any coding AI.

```text
Build this UI component as one self-contained HTML file with inline CSS and JavaScript, no frameworks and no external assets.

Component: "Folding Footer". A site footer whose link columns fold into tap-to-open groups on a phone.

How it works:
A responsive site footer. On wide screens it shows a brand blurb beside four link columns and a bottom bar with legal links and a back-to-top button. Under 720px each column heading becomes a real toggle button with aria-expanded, and its link list folds with a grid-row transition and a rotating plus icon; a matchMedia listener switches the headings between static and interactive so the semantics match what is on screen. Links have an underline that wipes in from the left on hover and focus. Back-to-top scrolls smoothly unless reduced motion is set.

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
