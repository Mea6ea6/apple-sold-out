<div align="center">
  <img src="images/x-icon/x-icon.svg" width="88" alt="AppleSoldOut icon">

# AppleSoldOut
**Landing page for a service that buys and exchanges used iPhones.**

[![Live demo](https://img.shields.io/badge/Live%20demo-open-111827?style=for-the-badge)](https://mea6ea6.github.io/apple-sold-out/)

[![HTML5](https://img.shields.io/badge/HTML5-E34F26?style=flat&logo=html5&logoColor=white)](#tech-stack) [![CSS3](https://img.shields.io/badge/CSS3-1572B6?style=flat&logo=css3&logoColor=white)](#tech-stack) [![JavaScript](https://img.shields.io/badge/JavaScript-F7DF1E?style=flat&logo=javascript&logoColor=black)](#tech-stack) [![Git](https://img.shields.io/badge/Git-F05032?style=flat&logo=git&logoColor=white)](#tech-stack) [![BEM](https://img.shields.io/badge/BEM-naming-444?style=flat)](#tech-stack)

<img src="docs/screenshots/home-desktop.png" width="720" alt="AppleSoldOut: hero section">
</div>

## About
A practice landing page (Yandex Practicum course) for a fictional iPhone buyback and exchange service. Besides the layout it practises component-style vanilla JavaScript: model cards are rendered from data through HTML templates, with tabs, a slider and a burger menu. Prices in the data are placeholders (`00.000~00.000 $`). Educational project, not affiliated with Apple.

## Screenshots
| Hero | Models tab (iPhone 14) | FAQ slider |
| --- | --- | --- |
| <img src="docs/screenshots/home-desktop.png" width="270" alt="Hero"> | <img src="docs/screenshots/models-desktop.png" width="270" alt="Models tab"> | <img src="docs/screenshots/faq-slider-desktop.png" width="270" alt="FAQ slider"> |

| Mobile | Mobile: models | Mobile: burger menu |
| --- | --- | --- |
| <img src="docs/screenshots/home-mobile.png" width="150" alt="Mobile home"> | <img src="docs/screenshots/models-mobile.png" width="150" alt="Mobile models"> | <img src="docs/screenshots/burger-mobile.png" width="150" alt="Mobile burger menu"> |

## Features
- Header with anchor navigation (Models, Services, FAQ) and a Telegram link (placeholder `href="#"`)
- **Tabs:** iPhone 16 / 15 / 14 / 13 / 12 / 11 / X switch the visible model list (`components/Tabs.js`)
- **Templates:** each generation has its own `<template>` and render script (`components/Models10.js` ... `Models16.js`) filled from arrays in `utils/constants.js` (title, colour dots, memory, price)
- **Services** section with five numbered advantages
- **FAQ slider** with left / right arrows that disable at the ends; shows 3, 2 or 1 cards depending on screen width (`components/Slider.js`)
- **Burger menu** for small screens (`components/Burger.js`)
- Adaptive layout with breakpoints at 1180 px, 800 px and 540 px; self-hosted Montserrat

## Tech stack
- HTML5 (`<template>`), CSS3, BEM class naming, CSS variables
- Vanilla JavaScript (no build step, plain `<script>` tags)
- Montserrat font, Git

## Project structure
```
index.html
components/    # Tabs, Slider, Burger and per-generation Models*.js renderers
utils/         # constants.js: model data
pages/         # main.css, main.js (renders cards)
variables/     # CSS custom properties
vendor/        # normalize.css, fonts
images/        # icons, photos, favicon
docs/          # README screenshots
```

## Getting started

No build step: it is plain static files.

```bash
git clone https://github.com/Mea6ea6/apple-sold-out.git
cd apple-sold-out
# open index.html in a browser, or serve the folder:
npx serve .
# alternative: python3 -m http.server 8000
```

## License / Notes
Educational project. Apple and iPhone are trademarks of Apple Inc.; images belong to their owners.
