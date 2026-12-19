<p align="center">
  <img src="img/icon.png" width="120" alt="Chune Music icon">
</p>

<h1 align="center">Chune Music website</h1>

<p align="center">The landing page for <b>Chune Music</b>, an iPhone player for Apple Music built around a click wheel.</p>

<p align="center">
  <a href="https://davisengr.github.io/chune-music-site/"><b>davisengr.github.io/chune-music-site</b></a>
</p>

<p align="center">
  <img src="img/home.jpg" width="180" alt="Home">
  <img src="img/player.jpg" width="180" alt="Now playing">
  <img src="img/crate.jpg" width="180" alt="Flipping through albums">
</p>

## What's on the page

- **Hero.** "Your Apple Music, on a wheel." with the app icon and an App Store note.
- **One wheel does it all.** Short looping videos of scrubbing, skipping and turning up the volume with the wheel.
- **Every cover sets the color.** How the app takes its tint from the album art.
- **A closer look.** A swipeable gallery of app screenshots.
- **Requirements and privacy.** What the app needs and what it keeps.
- **Contact.** The developer's email address.

## Files

| Path | What's there |
| --- | --- |
| `index.html` | The whole site: markup, styles and a small script, in one file. |
| `img/` | The app icon and screenshots. |
| `video/` | The wheel demo clips (`.mp4`) and their poster frames (`.jpg`). |
| `.nojekyll` | Tells GitHub Pages to serve the files as they are, without Jekyll. |

There is no build step and nothing to install. The only outside resource is the Archivo font from Google Fonts.

## Preview locally

Open `index.html` in a browser, or serve the folder so the videos load the same way they do online:

```sh
python3 -m http.server 8000
```

Then visit <http://localhost:8000>.

## Publishing

The site is served by GitHub Pages from the `main` branch. Push to `main` and the change is live within a minute or two.

## Updating screenshots and videos

The same images and clips live in the app repo under [`website/`](https://github.com/DavisEngr/chune-music/tree/main/website). When the app changes, replace the files here with new ones under the same names so `index.html` needs no edits. Keep screenshots as `.jpg` and videos as `.mp4` with a matching `.jpg` poster.

## Related

- App source: [DavisEngr/chune-music](https://github.com/DavisEngr/chune-music)
- Contact: [DavisEngr@pm.me](mailto:DavisEngr@pm.me)
