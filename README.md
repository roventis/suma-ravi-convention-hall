# Suma Ravi Convention Hall — Mandya

> **Room for the days that matter most.**

A single-file static website for **Suma Ravi Convention Hall** — a large, air-conditioned convention hall in V V Nagar, Mandya, Karnataka, on the Bangalore–Mysore Highway. Built for weddings, receptions, engagements and family functions, seating about 600 guests.

[![CI](https://github.com/roventis/suma-ravi-convention-hall/actions/workflows/ci.yml/badge.svg)](https://github.com/roventis/suma-ravi-convention-hall/actions/workflows/ci.yml)
[![HTML5](https://img.shields.io/badge/HTML5-E34F26?logo=html5&logoColor=white)](https://developer.mozilla.org/en-US/docs/Web/HTML)
[![Static Site](https://img.shields.io/badge/Static%20Site-No%20Build-6D5DF6)](index.html)
[![Render](https://img.shields.io/badge/Render-Deployed-46E3B7?logo=render)](https://render.com)
[![License: MIT](https://img.shields.io/badge/License-MIT-yellow.svg)](LICENSE)

## Contents

- [About](#about)
- [Features](#features)
- [Gallery](#gallery)
- [Tech Stack](#tech-stack)
- [Local Preview](#local-preview)
- [Deployment](#deployment)
- [Project Structure](#project-structure)
- [Limitations](#limitations)
- [License](#license)

## About

Suma Ravi Convention Hall stands in **V V Nagar, Mandya**, just off the **Bangalore–Mysore Highway** — easy for guests arriving from Mandya town, Mysore, or Bengaluru.

Inside is a single, generous hall: a high decorated ceiling, a wide stage framed for the ceremony, and seating for about **600 guests**, all of it air-conditioned. Outside, a green lawn and a carved stone mandapa pavilion give the day a second setting — for photographs, for the ceremony itself, or simply for guests to step out between events.

Booking is by phone, not by form: call **99865 63217** (+91 99865 63217) to check a date, visit the hall, and confirm in person. Prices are not listed on the site — they are settled over a call, depending on the date and what the day needs.

## Features

Everything below is on the live page — nothing here is planned or aspirational.

- **Full-screen photo hero** — the hall at first sight, with a transparent header that turns solid on scroll, and a facts strip: ~600 seats, fully air-conditioned, 4 kinds of occasion, one call to check a date.
- **The Hall** — about section with the hall's story, the lawn and stone mandapa, and a photograph of the main hall set for a wedding.
- **Occasions** — four kinds of day the hall hosts:
  - **Weddings** — large family weddings, the full ceremony with the stage dressed as the day asks.
  - **Receptions** — evening celebrations, room for every guest to be received properly.
  - **Engagements** — the first gathering of two families.
  - **Family & community functions** — milestone birthdays, naming ceremonies, community gatherings, up to ~600 guests.
- **The Spaces** — a photo gallery of the venue with a lightbox viewer (tap any photograph to look closer). See [Gallery](#gallery).
- **Booking** — three steps, no forms: call the hall, visit and see it, confirm your date. Plus an interactive **guest-fit planner**: pick the occasion and slide to your guest count (50–900) for a plain verdict on whether the day fits the hall's ~600 seats.
- **Location** — address (V V Nagar, Mandya, on the Bangalore–Mysore Highway), phone, and Google Maps directions links.
- **FAQ** — five questions answered on the page: capacity (~600), air-conditioning (yes), how to check a date (by phone), what it costs (settled over a call), and where the hall is.
- **Contact band** — one call checks the date, answers questions, and arranges a visit.
- **Design** — warm paper/maroon/gold palette, EB Garamond + Archivo typography, light and dark themes via `prefers-color-scheme`, scroll-reveal animations with reduced-motion support, responsive down to small phones.

## Gallery

The site carries **21 photographs** — the hero, the main hall, the stage (plain and dressed), the dining hall, the banquet hall, guest rooms, the lawn and stone mandapa at sunset, and the entrance portico. The eight gallery photographs are:

| Photograph | Caption |
|---|---|
| A wedding at the hall | Decorated stage |
| The main hall | ~600 seats |
| The stage | Ceremony |
| The stage, dressed | Floral canopy |
| Dressed for the day | Event setup |
| The dining hall | Long tables |
| The banquet hall | Receptions |
| Rooms for the family | Guest rooms |

All photographs are **embedded directly in `index.html` as base64 data** — there are no separate image files in this repository. Photographs are of the venue, via its JustDial, WeddingBazaar & Google Maps listings (credited in the site footer).

## Tech Stack

| Layer | Choice |
|---|---|
| Markup | Single static `index.html` — no build step, no framework |
| Styling | Hand-written CSS in the same file (custom properties, responsive, dark theme) |
| Scripting | Vanilla JavaScript in the same file (header state, scroll reveals, guest-fit planner, lightbox) |
| Fonts | EB Garamond + Archivo, loaded from Google Fonts |
| Hosting | Render static site (see [Deployment](#deployment)) |
| CI | GitHub Actions — HTML sanity check on every push (see `.github/workflows/ci.yml`) |

No dependencies, no backend, no tracking. The only network request beyond the page itself is the Google Fonts stylesheet.

## Local Preview

Open the file directly — no build, no server required:

```bash
# Option 1: open in your browser
open index.html        # macOS
xdg-open index.html    # Linux

# Option 2: serve locally (any static server works)
python3 -m http.server 8000
# then visit http://localhost:8000
```

> The page works offline except for the Google Fonts, which fall back to Georgia / system sans-serif without a connection.

## Deployment

The site deploys on **Render** as a free static site, from `render.yaml` in this repository.

### Method 1: 1-Click Render Blueprint

1. Go to the [Render Dashboard](https://dashboard.render.com/).
2. Click **New +** and select **Blueprint**.
3. Connect the repository `roventis/suma-ravi-convention-hall`.
4. Render reads `render.yaml` and deploys the live URL (e.g. `https://suma-ravi-convention-hall.onrender.com`).

### Method 2: Manual Static Site on Render

1. In the Render Dashboard, click **New +** → **Static Site**.
2. Select the repository `suma-ravi-convention-hall`.
3. Set:
   - **Build Command**: *(leave empty)*
   - **Publish Directory**: `.`
4. Click **Create Static Site**.

`render.yaml` sets a `Cache-Control: public, max-age=3600` header and rewrites all routes to `/index.html`.

## Project Structure

```
suma-ravi-convention-hall/
├── index.html                  # The entire site — markup, CSS, JS, 21 embedded photos
├── render.yaml                 # Render static-site blueprint
├── README.md                   # This file
├── LICENSE                     # MIT
├── CONTRIBUTING.md
├── SECURITY.md
├── SUPPORT.md
└── .github/
    └── workflows/
        └── ci.yml              # Static-site sanity check (HTML + config validation)
```

## Limitations

Stated honestly — these are known, not hidden:

- **Single 4.85 MB file.** All 21 photographs are base64-embedded in `index.html`, so the first load downloads the whole file at once. Splitting photos into separate files would speed up loading, but that is a restructure, not a quick fix — it is not done here.
- **No online booking or availability calendar.** Dates are checked by phone only.
- **No prices on the site.** Cost is settled over a call.
- **Google Fonts is the only external dependency.** Without a connection, the site falls back to system fonts.

## License

MIT — see [LICENSE](LICENSE). Copyright © 2026 Roventis Technologies.

---

*Built by [Roventis Technologies](https://github.com/roventis) for Suma Ravi Convention Hall, Mandya.*

## Built By

This website was built by [Roventis Technologies](https://roventis.dpdns.org) — web, mobile, and custom software for modern businesses, based in Mandya, Karnataka, India.


## Support

For help or questions about this website, see [SUPPORT.md](SUPPORT.md) or email roventistechnologies@gmail.com. Security issues should be reported as described in [SECURITY.md](SECURITY.md).

