# Add-on Plan Builder

Tick the extras you want and each one drops into a running total. Group: Page sections.

- Ready-made file: [addon-builder.html](./addon-builder.html)

Replace the {{PLACEHOLDERS}}, then paste this into any coding AI.

```text
Build this UI component as one self-contained HTML file with inline CSS and JavaScript, no frameworks and no external assets.

Component: "Add-on Plan Builder". Tick the extras you want and each one drops into a running total.

How it works:
A build-your-plan section. The left column lists add-ons as large checkbox cards with a name, one-line description and monthly price; the right column is a summary with the base plan, a line per selected add-on that animates in and out by height (grid rows 0fr to 1fr), and a total that counts to its new value. Checked cards get an accent outline and a ticked box with a drawn tick. The summary is sticky on wide layouts and sits below on narrow ones. The total is in a live region; the button label includes the total.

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
