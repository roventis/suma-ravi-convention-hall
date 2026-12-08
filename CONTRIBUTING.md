# Contributing

Thanks for wanting to improve the Suma Ravi Convention Hall website. This is a small, single-file static site — contributions stay simple on purpose.

## How to contribute

1. Fork the repository and create a branch from `main`.
2. Make your change. The whole site is `index.html` — markup, CSS and JavaScript in one file, with 21 photographs embedded as base64.
3. Preview locally before you push:
   ```bash
   python3 -m http.server 8000
   # then visit http://localhost:8000
   ```
4. Open a pull request against `main` and describe what changed and why. Screenshots help for visual changes.

## Guidelines

- **Keep it one file.** Do not split `index.html` into separate CSS/JS/image files without discussing it first — the single-file design is deliberate (see the README's Limitations section).
- **Keep the facts honest.** Venue details on the page — capacity (~600), facilities, phone number, location — must match reality. Do not add prices, facilities or contact details that are not verified.
- **Keep it fast to load.** New photographs should be sensibly sized before embedding; the file is already ~4.85 MB.
- **Keep it accessible.** Keep `alt` text on images, keep keyboard support on the lightbox, and respect `prefers-reduced-motion`.
- **No backend, no tracking, no dependencies** beyond Google Fonts.

## What not to change

- Do not add online booking, a contact form, or any feature that collects visitor data — booking is by phone, by design.
- Do not change the venue's phone number, address, or capacity figures without verification.
