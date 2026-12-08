# Time Wheel Picker

Two scrolling wheels for hours and minutes that snap into place, with a morning and afternoon switch. Group: Buttons and inputs.

- Ready-made file: [time-wheel-picker.html](./time-wheel-picker.html)

Replace the {{PLACEHOLDERS}}, then paste this into any coding AI.

```text
Build this UI component as one self-contained HTML file with inline CSS and JavaScript, no frameworks and no external assets.

Component: "Time Wheel Picker". Two scrolling wheels for hours and minutes that snap into place, with a morning and afternoon switch.

How it works:
A wheel time picker. Hours and minutes are scroll-snap columns with padding so the first and last values can reach the centre; the selected value is derived from scroll position on scroll, and values further from the centre fade and scale via a per-item distance variable. Each wheel is a focusable element with role="spinbutton", aria-valuenow and aria-valuetext, and responds to up and down arrows, Page Up and Down, Home and End by scrolling to the target item. An AM and PM pair of radio-style buttons completes the time, and the result is shown in a large readout and a live region. Clicking a value scrolls it to the centre.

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
