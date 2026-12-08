# Onboarding Parallax Pager

Welcome screens where the shapes drift at different speeds as you swipe. Group: Mobile app motion.

- Ready-made file: [onboard-parallax-pager.html](./onboard-parallax-pager.html)

Replace the {{PLACEHOLDERS}}, then paste this into any coding AI.

```text
Build this UI component as one self-contained HTML file with inline CSS and JavaScript, no frameworks and no external assets.

Component: "Onboarding Parallax Pager". Welcome screens where the shapes drift at different speeds as you swipe.

How it works:
A phone onboarding flow with three pages. A single value (0 to 2) is set by horizontal drags (with resistance at both ends) and snaps to the nearest page, or the next one after a quick flick, with a spring. Per page, the text block is offset by (index minus value) times the screen width; three decorative shapes use multipliers 1.5, 2.1 and 0.6 of that distance and rotate slightly with it, so they pass the text at different speeds. The screen background is interpolated between the three page colours. Dots: each dot width goes 7px to 22px by closeness to the value. The primary button reads Next and widens into Get started on the last page; Skip jumps to it. Arrow keys change page and each page is announced.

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
