# Scrolling Roadmap

A roadmap whose spine fills as you scroll and whose items can be filtered by status. Group: Page sections.

- Ready-made file: [timeline-roadmap.html](./timeline-roadmap.html)

Replace the {{PLACEHOLDERS}}, then paste this into any coding AI.

```text
Build this UI component as one self-contained HTML file with inline CSS and JavaScript, no frameworks and no external assets.

Component: "Scrolling Roadmap". A roadmap whose spine fills as you scroll and whose items can be filtered by status.

How it works:
A product roadmap on a vertical spine. Items are grouped under quarter headings, each with a status chip (shipped, building, planned), a title and a sentence. A fill line on the spine tracks scroll position through the list, computed from the list bounding box on scroll and resize, and each item marker lights up once the fill passes it. Items fade and rise in with an IntersectionObserver. Filter chips with aria-pressed hide items of other statuses and hide any quarter left empty, with a count announced in a live region. The spine is a decorative connector, not a border on the cards.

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
