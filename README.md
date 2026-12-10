<p align="center"><img src="icon.svg" width="96" alt="Eye Studio icon"></p>

<h1 align="center">👁️ Eye Studio (Göz Atölyesi)</h1>

<p align="center">
  <img alt="HTML5" src="https://img.shields.io/badge/HTML5-E34F26?logo=html5&logoColor=white">
  <img alt="CSS3" src="https://img.shields.io/badge/CSS3-1572B6?logo=css3&logoColor=white">
  <img alt="JavaScript" src="https://img.shields.io/badge/JavaScript-F7DF1E?logo=javascript&logoColor=black">
  <img alt="Mobile first" src="https://img.shields.io/badge/mobile-first-5CE1E6">
  <img alt="Languages" src="https://img.shields.io/badge/languages-TR%20%7C%20EN-FFC857">
</p>

A modern, mobile-first (Android-friendly) web app with eye exercises for speed reading.
The whole app is a single `index.html` file: no installation, build step or server required.

> **Live demo:** [isikerenn.github.io/Goz-Atolyesi](https://isikerenn.github.io/Goz-Atolyesi/)

![Overview](screenshots/00-overview.png)

## Features

- **5 eye exercises:** tracking, line jumps, peripheral vision, word flash reading and expanding focus
- **Selectable daily goal (5 / 10 / 15 min):** a progress card on the home screen shows percentage and minutes; your choice is saved
- **Statistics:** total time, day streak, weekly activity bars and peripheral vision records
- **Turkish / English:** the whole interface switches with one tap; your choice is saved
- **Dark / light theme:** follows the phone's theme on first launch; switch it any time with the sun / moon button on the home screen, and your choice is saved
- **Works offline:** data stays on your device only, with no account or server

## Exercises

<p align="center"><img src="screenshots/09-exercises.png" width="320" alt="Exercises area"></p>

The exercises area shows Tracking line as a wide card on top and the other four exercises as tiles below. Each card has a small drawing of its exercise screen, a short description and the skill it trains.

| | Exercise | What it does |
|---|---|---|
| <img src="screenshots/04-tracking-line.png" width="180" alt="Tracking line"> | **Tracking line** | Follow the light with your eyes only. Horizontal, vertical, infinity and circle patterns with a 1–10 speed setting. Builds smooth line tracking. |
| <img src="screenshots/05-line-jumps.png" width="180" alt="Line jumps"> | **Line jumps** | The light jumps between the start and end of a line (zigzag or random). Speeds up your eye jumps (saccades) while reading. |
| <img src="screenshots/06-peripheral-vision.png" width="180" alt="Peripheral vision"> | **Peripheral vision** | Keep your eyes on the center and find the numbers in order, starting from 1 (Schulte table). Comes in 3×3, 4×4 and 5×5, with a separate best time for each size. |
| <img src="screenshots/07-word-flash.png" width="180" alt="Word flash reading"> | **Word flash reading** | Words flow at a single point. Read one, two or three words at a time at 150–900 words per minute. You can paste your own text. |
| <img src="screenshots/08-expanding-focus.png" width="180" alt="Expanding focus"> | **Expanding focus** | Look at the center dot and try to see letters, numbers or mixed characters as they expand to the left and right at the same time. |

## Statistics, goal and theme

| Home | Statistics | Light theme |
|---|---|---|
| <img src="screenshots/01-home.png" width="250" alt="Home"> | <img src="screenshots/02-statistics.png" width="250" alt="Statistics"> | <img src="screenshots/03-light-theme.png" width="250" alt="Light theme"> |

- The daily goal card shows today's practice time against your chosen goal (5, 10 or 15 minutes). Change the goal with the buttons at the bottom of the card.
- The weekly activity bars (Mon–Sun) fill up relative to the selected goal. A day that reaches the goal turns cyan.
- Peripheral vision records for 3×3, 4×4 and 5×5 are listed side by side.
- The sun / moon button next to the language switch toggles between the dark and light theme.

## Usage

**On a computer:** open `index.html` in your browser.

**On Android:**
1. Open the [live demo](https://isikerenn.github.io/Goz-Atolyesi/) in Chrome.
2. Choose **Add to Home screen** from the menu. The app then opens from its own icon, full screen.

**To publish your own copy with GitHub Pages:** in the repository go to *Settings → Pages* and select the `main` branch and the `/ (root)` folder.

## How data is stored

All data is kept in the browser's `localStorage` under the `goz` key:
daily practice times, the selected goal, total time, practice days, peripheral vision records, and the language and theme choice.

- Data belongs to that device and browser and is never sent anywhere.
- Clearing the browser's data also erases your history.

## Technical details

- Plain HTML, CSS and JavaScript (no framework, no build step)
- Fonts: Bricolage Grotesque and Figtree (Google Fonts, with a system font fallback)
- Mobile-first, safe-area (notch) aware, supports `prefers-color-scheme` and a manual theme toggle
- `manifest.json` for installing to the Android home screen

```
goz-atolyesi/
├── index.html        # the entire app
├── manifest.json     # Android "Add to Home screen" settings
├── icon.svg          # app icon
├── README.md
└── screenshots/      # README images
```

## Roadmap

- Reading speed test (words-per-minute measurement)
- Daily reminder notification
- Data export / import (backup)
- Native Android app (Kotlin / Jetpack Compose or Flutter)
