<p align="center">
  <a href="https://motion.digitero.dev"><img src=".github/banner.png" alt="Motion Commons: free animated website templates and components" width="100%"></a>
</p>

<p align="center">
  <b>Free animated website templates and UI components. One HTML file each. No build step.</b><br>
  <a href="https://motion.digitero.dev">Browse and preview live</a> ·
  <a href="dist/README.md">All templates</a> ·
  <a href="dist/components/README.md">All components</a> ·
  <a href="CREDITS.md">Credits</a>
</p>

<p align="center">
  <img alt="140 templates" src="https://img.shields.io/badge/templates-140-ff5630">
  <img alt="17 looks each" src="https://img.shields.io/badge/looks-17%20each-ffb224">
  <img alt="1,023 components" src="https://img.shields.io/badge/components-1%2C023-2d55f5">
  <img alt="MIT licence" src="https://img.shields.io/badge/licence-MIT-111">
  <img alt="Photos CC0" src="https://img.shields.io/badge/photos-CC0-111">
</p>

---

## What's inside

| Part | What you get |
|---|---|
| **140 landing-page templates** | Each is a complete page (nav, hero, features, products, reviews, pricing, FAQ, sign-up, footer) built around one signature motion effect. |
| **17 looks each** | The original look plus 16 industry styles (coffee, bakery, SaaS, fintech, fashion, travel and more), each with its own palette, type, copy and photos. That's 2,380 ready-to-use pages. |
| **1,023 components** | Heroes, backgrounds, buttons, cards, menus, loaders, scroll reveals, icons, dashboards and illustrations. |
| **An AI prompt for every file** | Next to each `.html` sits a `.prompt.md` that describes the motion, so ChatGPT, Claude, Gemini or Cursor can rebuild it with your brand. |

Everything is plain HTML, CSS and JavaScript: no framework, no dependencies, no build step. Every effect respects
`prefers-reduced-motion` and works with touch.

## Quick start

```bash
git clone https://github.com/jaykgeek888/motion-commons
open motion-commons/dist/receipt/coffee.html
```

Or grab a single file: open it on GitHub, choose **Download raw file**, then open it in a browser.
Photos load from `public/img/`, so if you move a file on its own, use the download on
[motion.digitero.dev](https://motion.digitero.dev) instead. That version has the photos built in and works offline.

## A few templates

<table>
  <tr>
    <td width="33%"><a href="https://motion.digitero.dev/templates/scroll-scrub/?style=coffee"><img src=".github/gallery/scroll-scrub--coffee.webp" alt="Scroll-Scrubbed Product template, coffee look"></a><br><b>Scroll-Scrubbed Product</b><br><sub>scroll · <a href="dist/scroll-scrub/coffee.html">HTML</a> · <a href="dist/scroll-scrub/coffee.prompt.md">prompt</a></sub></td>
    <td width="33%"><a href="https://motion.digitero.dev/templates/carousel-3d/?style=fashion"><img src=".github/gallery/carousel-3d--fashion.webp" alt="3D Card Carousel template, fashion look"></a><br><b>3D Card Carousel</b><br><sub>drag · <a href="dist/carousel-3d/fashion.html">HTML</a> · <a href="dist/carousel-3d/fashion.prompt.md">prompt</a></sub></td>
    <td width="33%"><a href="https://motion.digitero.dev/templates/receipt/?style=coffee"><img src=".github/gallery/receipt--coffee.webp" alt="Printing Receipt template, coffee look"></a><br><b>Printing Receipt</b><br><sub>load · <a href="dist/receipt/coffee.html">HTML</a> · <a href="dist/receipt/coffee.prompt.md">prompt</a></sub></td>
  </tr>
  <tr>
    <td><a href="https://motion.digitero.dev/templates/neon-sign/"><img src=".github/gallery/neon-sign.webp" alt="Neon Sign template"></a><br><b>Neon Sign</b><br><sub>ambient · <a href="dist/neon-sign/original.html">HTML</a> · <a href="dist/neon-sign/original.prompt.md">prompt</a></sub></td>
    <td><a href="https://motion.digitero.dev/templates/balloons/?style=travel"><img src=".github/gallery/balloons--travel.webp" alt="Hot-Air Balloons template, travel look"></a><br><b>Hot-Air Balloons</b><br><sub>click · <a href="dist/balloons/travel.html">HTML</a> · <a href="dist/balloons/travel.prompt.md">prompt</a></sub></td>
    <td><a href="https://motion.digitero.dev/templates/slide-puzzle/?style=gaming"><img src=".github/gallery/slide-puzzle--gaming.webp" alt="Sliding Puzzle template, gaming look"></a><br><b>Sliding Puzzle</b><br><sub>click · <a href="dist/slide-puzzle/gaming.html">HTML</a> · <a href="dist/slide-puzzle/gaming.prompt.md">prompt</a></sub></td>
  </tr>
  <tr>
    <td><a href="https://motion.digitero.dev/templates/mercury-flow/?style=skincare"><img src=".github/gallery/mercury-flow--skincare.webp" alt="Liquid Metal Hero template, skincare look"></a><br><b>Liquid Metal Hero</b><br><sub>pointer · <a href="dist/mercury-flow/skincare.html">HTML</a> · <a href="dist/mercury-flow/skincare.prompt.md">prompt</a></sub></td>
    <td><a href="https://motion.digitero.dev/templates/window-blinds/?style=realestate"><img src=".github/gallery/window-blinds--realestate.webp" alt="Window Blinds template, real estate look"></a><br><b>Window Blinds</b><br><sub>scroll · <a href="dist/window-blinds/realestate.html">HTML</a> · <a href="dist/window-blinds/realestate.prompt.md">prompt</a></sub></td>
    <td><a href="https://motion.digitero.dev/templates/live-chart/?style=fintech"><img src=".github/gallery/live-chart--fintech.webp" alt="Live Savings Chart template, fintech look"></a><br><b>Live Savings Chart</b><br><sub>click · <a href="dist/live-chart/fintech.html">HTML</a> · <a href="dist/live-chart/fintech.prompt.md">prompt</a></sub></td>
  </tr>
</table>

<p align="center"><a href="dist/README.md"><b>See all 140 templates →</b></a></p>

## How the files are laid out

```
dist/
  <template>/
    original.html          the template in its own look
    original.prompt.md     the AI prompt for it
    coffee.html            the same template dressed as a coffee roaster
    coffee.prompt.md
    …                      one pair per look (16 industries)
  components/
    <component>.html       one file per component
    <component>.prompt.md
public/img/                photos the files load (CC0), with credits.json
```

The 16 industry looks: coffee roaster, bakery, fitness gym, SaaS startup, fashion label, real estate, travel agency,
record label, skincare brand, restaurant, fintech app, kids learning, yoga studio, indie game, florist and pet supplies.
Every brand in them is made up.

## Rebuild one with your brand

1. Open the `.prompt.md` next to the file you like.
2. Fill in your brand name, colours, copy and audience at the top.
3. Paste it into any coding AI and ask for one self-contained HTML file.

The form on [motion.digitero.dev](https://motion.digitero.dev) does step 2 for you and copies the finished prompt.

## Licence

- **Code:** [MIT](LICENSE). Use it in personal, client and commercial work, no credit needed on sites you build.
- **Photos:** CC0 (public domain), listed with their sources in [CREDITS.md](CREDITS.md).
- **Icons:** the animated icon sets use outlines from [Lucide](https://lucide.dev) under the ISC licence. The notice
  sits at the top of each icon file.

If you republish the templates themselves as a collection, keep the licence file.

---

<p align="center"><sub>Made by Jayson Supsup · <a href="https://motion.digitero.dev">motion.digitero.dev</a></sub></p>
