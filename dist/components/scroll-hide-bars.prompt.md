# Bars that Hide on Scroll

The header and tab bar slide away as you read down and come straight back when you scroll up. Group: Mobile app motion.

- Ready-made file: [scroll-hide-bars.html](./scroll-hide-bars.html)

Replace the {{PLACEHOLDERS}}, then paste this into any coding AI.

```text
Build this UI component as one self-contained HTML file with inline CSS and JavaScript, no frameworks and no external assets.

Component: "Bars that Hide on Scroll". The header and tab bar slide away as you read down and come straight back when you scroll up.

How it works:
A phone article screen with a fixed header (64px) and bottom tab bar (62px) over a scrolling column. An offset between 0 and 64 tracks the bars: each scroll event adds the change in scroll position to it, clamped, so the bars move 1:1 with the content in both directions; at the very top the offset is forced to 0. The header translates up by the offset and the tab bar down by the same proportion, with no transition while scrolling. 140ms after the last scroll event the offset snaps to 0 or 64, whichever is nearer, with a 220ms ease. A 2px progress line at the bottom edge of the header scales with scroll position. The scroller is focusable so arrow keys and Page Down work.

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
