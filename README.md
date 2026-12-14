# Bantay Bahura 🐠

**Citizen-science reef observation and coral photo mapping for Barangay Kamanga, Maasim, Sarangani, Philippines.**

Bantay Bahura ("reef guardian") lets community members, students and a research team record reef conditions and map geotagged coral photos after the 8 June 2026 Mw 7.8 offshore Sarangani earthquake. It is an installable Progressive Web App (PWA) backed by Supabase, so every user shares the same live data.

**Live app (Vercel):** https://bantay-bahura.vercel.app/
**Mirror (GitHub Pages):** https://argiemediavillac-dev.github.io/bantay-bahura/

## Accounts and roles

1. Open the app and choose **Create an account** (name, email, password). Confirm the email link.
2. The **first account becomes the project admin**. Everyone after that starts as **Pending approval** (view only).
3. The admin assigns a role under **Settings & Users**:

| Role | Can do |
| --- | --- |
| Community Reporter | Submit reef observations and fixed-point photos |
| Student Validator | Report, validate others' reports, add sites, export |
| Uploader (Research Team) | Report, upload and map coral photos, export |
| Faculty / Project Admin | Everything, including users, settings and import |
| LGU / MPA Contact, Pending approval | View only |

Permissions are enforced on the server with Postgres row level security, not only in the app.

## Features

- **Coral photo map:** upload one or many photos; place each by the GPS saved in the photo, a pin dropped on the map, or the dive boat's surface GPS point (GPS does not work underwater). Pins open the photo, coordinates, date, depth and notes, with an **Open in Google Maps** button
- Gallery with filters by site, date and depth; CSV and KML (Google Earth) export
- Reef observation reports with a severity rubric, CoralWatch bleaching score and post-earthquake categories
- Validation through a server function: no self-review, a reason is required to reject, and every review is kept in the report's history
- Site registry, fixed-point photos, attention sites and a printable community brief
- **Live sync:** changes by any user appear for everyone
- **Weak signal:** reports and photos saved without a connection stay on the phone and upload automatically when signal returns

## Architecture

| Part | Technology |
| --- | --- |
| App | Single-page PWA (`index.html`), Leaflet maps, service worker (`sw.js`) |
| Database and sign-in | Supabase (Postgres with row level security, Supabase Auth) |
| Photos | Private Supabase Storage bucket `media`, shown through short-lived signed links |
| Hosting | Vercel (static), GitHub Pages mirror |

The Supabase key in `index.html` is the publishable key, which is designed to be public; row level security decides what each signed-in user can read or change.

## Install on a phone

Open the live app in Chrome (Android) or Safari (iPhone) and choose **Add to Home screen** / **Install app**.

## Research context

Developed for a study in the Sustainable Development Studies program, Mindanao State University – General Santos.

Map imagery © Esri, Maxar, Earthstar Geographics; map data © OpenStreetMap contributors, © CARTO.
