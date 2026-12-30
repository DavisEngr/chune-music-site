# Chune Music: Website

The landing page for Chune Music, an iPhone player for Apple Music built around a wheel. It
is a single static page with no build step: a hero with the app icon, short looping videos of the
wheel (scrub and skip), how every cover sets the app's color, a swipeable gallery of
screenshots, what the app needs and what it keeps, and a way to get in touch.

## Files

| Path | What it is |
| --- | --- |
| `index.html` | The home page: markup, styles and a small script in one file |
| `privacy.html` | The privacy policy, linked from the app and the App Store page |
| `img/` | The app icon and the screenshots used in the gallery |
| `video/` | The wheel demo clips (`.mp4`) and their poster frames (`.jpg`) |
| `fonts/` | The Archivo font (`.woff2`) and its licence (`OFL.txt`) |
| `.nojekyll` | Tells GitHub Pages to serve the files as they are, without Jekyll |

Everything is served from this repository, the Archivo font included, so the page makes no requests to
other sites. No third-party scripts are used.

## Previewing

1. Clone the repository.
2. Run `python3 -m http.server 8000` in its folder.
3. Open `http://localhost:8000` in a browser.

## Publishing

The site is served by GitHub Pages from the `main` branch. A push to `main` is live within a
minute or two.

## Updating screenshots and videos

This repository is the only copy of the site's images and clips. Replace files here with new ones
under the same names so `index.html` needs no changes. Screenshots stay `.jpg`, and each `.mp4` keeps
a matching `.jpg` poster.
