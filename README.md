# Chune Music: Website

The landing page for Chune Music, an iPhone player for Apple Music built around a wheel. It
is a single static page with no build step: a working wheel over full-width album art, the six demo
covers (picking one recolors the whole page), the wheel's gestures, screenshots, features, what the app
keeps, and a way to get in touch.

## Files

| Path | What it is |
| --- | --- |
| `index.html` | The home page: markup, styles and a small script in one file |
| `privacy.html` | The privacy policy, linked from the app and the App Store page |
| `img/` | The app icon and its alternates (`icon*.png`), the screenshots (`player.jpg`, `home.jpg`, `crate.jpg`, `queue.jpg`, `pastel.jpg`, `passport.jpg`, `passport-card.jpg`, `artist.jpg`, `listening.jpg`, `replay.jpg`), the same screens in an iPhone 18 Pro Max frame (`phone-*.webp`, used on the page), `share.jpg` for link previews, Apple's App Store badge (`app-store.svg`, not to be altered), and the demo songs' artwork: `hero-*.jpg` fills the first screen, `cover-*.jpg` is the square cover |
| `video/` | The wheel demo clips (`.mp4`) and their poster frames (`.jpg`), not used on the page at the moment |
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

The page shows the `phone-*.webp` pictures, so rebuild those when a screenshot changes. The frame is
Apple's own, from [Apple Design Resources](https://developer.apple.com/design/resources/#product-bezels)
(iPhone 18 Pro Max, Silver, Portrait). Put the screenshot behind the frame's clear screen area and save
the two as one picture. Follow Apple's
[marketing guidelines](https://developer.apple.com/app-store/marketing/guidelines/#section-products):
no added shadows, tilting or cropping. Don't add the empty frame file to this repository, because
Apple's licence doesn't allow sharing it on its own.

## Covers and colors

The artwork was drawn with the app's own cover code (`Sources/ArtRenderer.swift` in the app). Each song's
name, length and four page colors are in the `songs` list in `index.html`, in the same order as the
covers in the page.
