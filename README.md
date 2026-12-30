# SafarHisaab: Family Trip Expenses

Split trip expenses by head or family, track fuel, settle up and share reports. No sign-up needed.

**Open the app:** https://discoverindiabyroad-design.github.io

## Features

- Split per head or per family, or mark an expense as personal
- Members can leave and rejoin during a trip
- Fuel, food, stay, parking, toll and other categories
- Shared trip fund
- Bill scanning (check the figures before saving)
- Fuel price, litres, mileage and pump location
- Balances, "who pays whom", charts and budget tracking
- WhatsApp summaries, PDF reports and CSV export
- Close trips and view them later
- Backup and restore

## Install on Android

1. Open the app link in Chrome.
2. Tap **⋮ → Add to Home screen → Install**.

## Your data

Trip data is stored only on your device and is not synced between phones. Clearing the browser's site data erases it, so save a backup regularly (**Trip → Save backup file**).

The first bill scan, the first PDF report and pump name lookup need an internet connection.

See the [privacy policy](https://discoverindiabyroad-design.github.io/privacy.html).

## Files

| File | Purpose |
|---|---|
| `index.html` | The app |
| `manifest.json` | Install settings |
| `sw.js` | Offline support |
| `privacy.html` | Privacy policy |
| `icon-192.png`, `icon-512.png` | App icons |

## Third-party services

- [Tesseract.js](https://github.com/naptha/tesseract.js) for bill reading
- [html2canvas](https://github.com/niklasvh/html2canvas) and [jsPDF](https://github.com/parallax/jsPDF) for PDF reports
- [OpenStreetMap](https://www.openstreetmap.org/copyright) data through the Overpass API for pump names
