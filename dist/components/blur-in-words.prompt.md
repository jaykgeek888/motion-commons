# Blur-in Paragraph

Words come into focus one after another as the paragraph appears. Group: Text and numbers.

- Ready-made file: [blur-in-words.html](./blur-in-words.html)

Replace the {{PLACEHOLDERS}}, then paste this into any coding AI.

```text
Build this UI component as one self-contained HTML file with inline CSS and JavaScript, no frameworks and no external assets.

Component: "Blur-in Paragraph". Words come into focus one after another as the paragraph appears.

How it works:
A word-by-word reveal for introductory paragraphs. Split the text into word spans; each starts at opacity 0.08, blurred by 8px and shifted down 6px, and transitions to clear with a delay of index times 45ms (capped so long paragraphs finish within about two seconds). Trigger once per paragraph with an IntersectionObserver at 30% visibility. Words wrap naturally because spans are inline-block with normal spaces between them. The paragraph keeps its text for assistive tech through aria-label with the spans hidden. Show the full text immediately under reduced motion.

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
