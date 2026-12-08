# Step-by-step Loader

A list of stages that tick off one after another while something long runs. Group: Data and feedback.

- Ready-made file: [step-checklist-loader.html](./step-checklist-loader.html)

Replace the {{PLACEHOLDERS}}, then paste this into any coding AI.

```text
Build this UI component as one self-contained HTML file with inline CSS and JavaScript, no frameworks and no external assets.

Component: "Step-by-step Loader". A list of stages that tick off one after another while something long runs.

How it works:
A multi-stage progress indicator for long operations. Stages are list items with three states: pending (dim), active (spinner and bold label) and done (tick drawn with stroke-dashoffset, plus elapsed seconds). An overall bar fills by completed share. Run the demo with simulated durations; make the third stage fail once with an inline message and a "Try again" button that resumes from there. The list is an ordered list, the current stage has aria-current="step", and a live region announces each transition. A restart button replays it.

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
