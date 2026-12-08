# Filterable Changelog

Release notes with a date that sticks beside each entry and tags you can filter by. Group: Page sections.

- Ready-made file: [changelog-list.html](./changelog-list.html)

Replace the {{PLACEHOLDERS}}, then paste this into any coding AI.

```text
Build this UI component as one self-contained HTML file with inline CSS and JavaScript, no frameworks and no external assets.

Component: "Filterable Changelog". Release notes with a date that sticks beside each entry and tags you can filter by.

How it works:
A changelog page. Releases render from data as articles in a two-column grid: a sticky aside with version and date, and a list of changes each prefixed by a coloured type tag (new, improved, fixed). Filter chips with aria-pressed hide lines of other types and hide releases left with nothing, announcing the count. Each release heading has a copy-link button that writes the page URL plus the release anchor to the clipboard and confirms with a brief label change. Releases fade in as they enter the viewport. On narrow screens the aside sits above its release and stops being sticky.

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
