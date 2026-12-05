# Tally-Board

**Multi-counter tracker with day, week, month and year limits, 11 colour themes, offline use and JSON/CSV export.**

[**Open the live app →**](https://tallyboard-three.vercel.app)

![PWA](https://img.shields.io/badge/PWA-installable-0E5566?style=flat-square)
![Offline](https://img.shields.io/badge/works-offline-B5471F?style=flat-square)
![Export](https://img.shields.io/badge/export-JSON%20%2F%20CSV-5B4A8B?style=flat-square)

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

<!-- PUT IMAGE HERE: home screen -->
<img width="1901" height="868" alt="image" src="https://github.com/user-attachments/assets/f9bb6239-6a09-4588-ac07-6711018a2e1d" />
<br>
<p>
  <img src="https://github.com/user-attachments/assets/8373fbe9-c7ca-4469-ae4b-45f2e13d52ac" width="280" alt="Counters screen">
  &nbsp;&nbsp;
  <img src="https://github.com/user-attachments/assets/8783737e-b246-4b87-b60d-ee80fdf0438e" width="280" alt="Themes screen">
</p>

### Counters and limits

<!-- PUT IMAGE HERE: counters list and the limit settings -->
<img width="1897" height="871" alt="image" src="https://github.com/user-attachments/assets/0d584d90-e99f-43d2-af81-d80babf61aef" />


### Themes

<!-- PUT IMAGE HERE: theme picker / different colour themes -->
<img width="1897" height="870" alt="image" src="https://github.com/user-attachments/assets/123e1a2f-793b-4ade-a0f0-6341c3cb0656" />


### Export

<!-- PUT IMAGE HERE: JSON / CSV export screen -->
<img width="1917" height="1015" alt="image" src="https://github.com/user-attachments/assets/bdeaeeff-3feb-4805-ab46-31257042a863" />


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
