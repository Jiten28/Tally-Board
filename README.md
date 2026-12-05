# Tally-Board

**Multi-counter tracker with day, week, month and year limits, 11 colour themes, offline use and JSON/CSV export.**

[**Open the live app →**](https://tallyboard-three.vercel.app)

![PWA](https://img.shields.io/badge/PWA-installable-0E5566?style=flat-square)
![Offline](https://img.shields.io/badge/works-offline-B5471F?style=flat-square)
![Export](https://img.shields.io/badge/export-JSON%20%2F%20CSV-5B4A8B?style=flat-square)

<p align="center">
  <img src="docs/img/home-mobile.png" alt="Tally-Board home screen on a phone" width="280">
  &nbsp;&nbsp;
  <img src="docs/img/counters-mobile.png" alt="Multiple counters with limits" width="280">
  &nbsp;&nbsp;
  <img src="docs/img/themes-mobile.png" alt="Colour themes" width="280">
</p>

---

## What it is

Tally-Board lets you keep several counters on one board and give each one a limit per day, week, month or year. It installs like an app, works without internet after the first visit, and lets you export your data as JSON or CSV.

---

## Features

- **Multiple counters** on a single board
- **Limits** per day, week, month and year
- **11 colour themes**
- **Offline use** as an installable PWA
- **Export** your data as JSON or CSV

---

## Screenshots

### Home

![Home screen on a computer](<img width="1901" height="868" alt="image" src="https://github.com/user-attachments/assets/b15bcecc-a378-47ee-8563-8366de28835c" />
)

### Counters and limits

<p>
  <img src="<img width="720" height="1600" alt="image" src="https://github.com/user-attachments/assets/830d50ec-0b70-4090-b06d-7a94e4c45777" />
" alt="Counters on a phone" width="280">
  &nbsp;&nbsp;
  <img src="<img width="720" height="1600" alt="image" src="https://github.com/user-attachments/assets/127b7ab5-419d-4535-84a7-67708f82fff1" />
" alt="Setting day, week, month and year limits" width="280">
</p>

### Themes

![All 11 colour themes](docs/img/themes-grid.png)

### Export

<p>
  <img src="docs/img/export-mobile.png" alt="JSON and CSV export" width="280">
</p>

---

## Install

Open **<https://tallyboard-three.vercel.app>** and choose **Install app** in your browser. On iPhone: Share > Add to Home Screen. After the first visit it opens without internet.

## Run it yourself

The app is plain static files, so any static server works:

```
python3 -m http.server 8000     # then open http://localhost:8000
```

To deploy, upload the folder to Vercel, Netlify or GitHub Pages.

| File | What it is |
| ---- | ---------- |
| `index.html` | The app |
| `manifest.webmanifest` | Install metadata and icons |
| `sw.js` | Service worker that enables offline use |
| `icon.svg`, `icon-180.png`, `icon-192.png`, `icon-512.png` | App icons |

---

## Author

Created and maintained by **Jiten Kumar**, AI/ML Engineer and Data Scientist, Hyderabad, India.
GitHub: [Jiten28](https://github.com/Jiten28) · Live app: <https://tallyboard-three.vercel.app>
