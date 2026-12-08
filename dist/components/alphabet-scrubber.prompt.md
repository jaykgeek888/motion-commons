# Alphabet Scrubber

Slide a finger down the A to Z rail and the list jumps along with a large letter bubble beside it. Group: Mobile app motion.

- Ready-made file: [alphabet-scrubber.html](./alphabet-scrubber.html)

Replace the {{PLACEHOLDERS}}, then paste this into any coding AI.

```text
Build this UI component as one self-contained HTML file with inline CSS and JavaScript, no frameworks and no external assets.

Component: "Alphabet Scrubber". Slide a finger down the A to Z rail and the list jumps along with a large letter bubble beside it.

How it works:
A phone contacts screen with a scrolling list grouped under sticky letter headings and a vertical rail of the letters A to Z on the right edge. Pressing or dragging on the rail maps the pointer height to a letter; the list scrolls instantly so that letter’s heading is at the top (letters with no entries use the next letter that has some, and are drawn fainter). While scrubbing, each rail letter scales and shifts left by an amount that falls off with its distance from the pointer (a fisheye of about three letters either side), and a round bubble with the current letter sits to the left of the rail at the pointer height. Releasing shrinks the bubble away. When the list is scrolled by hand the rail highlights the letter of the heading currently at the top. The rail is a slider for the keyboard: Up and Down move one letter.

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
