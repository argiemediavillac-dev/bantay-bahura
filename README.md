# Bantay Bahura 🐠

**Citizen-science reef observation and coral photo mapping for Barangay Kamanga, Maasim, Sarangani, Philippines.**

Bantay Bahura ("reef guardian") lets community members, students and a research team record reef conditions and map geotagged coral photos after the 8 June 2026 Mw 7.8 offshore Sarangani earthquake. It is an installable Progressive Web App (PWA) that works offline.

**Live app:** https://argiemediavillac-dev.github.io/bantay-bahura/

> Prototype. All data are stored only in the browser of the device you use. Demo accounts have no passwords. Do not enter sensitive personal data.

## Features

- **Accounts and roles:** Community Reporter, Student Validator, Uploader (Research Team), Faculty/Project Admin and LGU/MPA Contact (view only)
- **Coral photo map:** upload one or many photos and place each one using
  - GPS saved in the photo (read from EXIF),
  - a pin dropped on the map, or
  - the dive site's surface or boat GPS point (GPS does not work underwater)
- Photos are compressed on the phone and shown as pins on a satellite map of Maasim, with an **Open in Google Maps** button
- Gallery with filters by site, date range and depth
- **Reef observation reports** with a severity rubric, CoralWatch bleaching score and post-earthquake categories
- **Validation workflow** with notes, adjusted severity and review history; validators cannot review their own reports
- Site registry, fixed-point photo records, attention-site detection and a printable community brief
- Exports: CSV, GeoJSON, KML (Google Earth) and JSON backup, plus JSON import to merge data from several phones

## Install on a phone

1. Open the live app link in Chrome (Android) or Safari (iPhone).
2. Choose **Add to Home screen** (Chrome may offer **Install app**).
3. Open it once while online so the app, map library and map tiles you viewed are saved for offline use.

GPS and camera access need the HTTPS link above; they do not work when the file is opened directly from a phone's storage.

## Files

| File | Purpose |
| --- | --- |
| `index.html` | The whole app (HTML, CSS and JavaScript) |
| `manifest.webmanifest` | App name, colours and icons for installation |
| `sw.js` | Service worker: offline app shell, map libraries and recent map tiles |
| `icons/` | App icons |

## Roadmap

The next version moves data to a shared PHP + MySQL server with real sign-in, cloud photo storage, background sync and SMS alerts, so the whole research team sees each other's records.

## Research context

Developed for a study in the Sustainable Development Studies program, Mindanao State University – General Santos.

Map imagery © Esri, Maxar, Earthstar Geographics; map data © OpenStreetMap contributors, © CARTO.
