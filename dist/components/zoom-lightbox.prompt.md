# Zoom Lightbox

A thumbnail grows from its place into a full-screen view. Group: Cards and galleries.

- Ready-made file: [zoom-lightbox.html](./zoom-lightbox.html)

Replace the {{PLACEHOLDERS}}, then paste this into any coding AI.

```text
Build this UI component as one self-contained HTML file with inline CSS and JavaScript, no frameworks and no external assets.

Component: "Zoom Lightbox". A thumbnail grows from its place into a full-screen view.

How it works:
An image grid where clicking a thumbnail opens a modal <dialog>. The large image is laid out at its final size and first transformed to sit exactly over the thumbnail (cover-fit, matching corner radius), then the transform is released so it grows into place while the backdrop fades in; closing plays it backwards before the dialog closes, including on Esc. Previous and next buttons and arrow keys switch pictures; the alt text is the caption; focus returns to the thumbnail.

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
