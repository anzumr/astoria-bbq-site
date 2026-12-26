# Astoria BBQ website

100% halal Texas BBQ · 21-76 31st St, Astoria, NY 11105 · (718) 808-4925 · open daily 11 AM to 11 PM.

A static site with no build step: open `index.html` or serve the folder.

| File | What it is |
|---|---|
| `index.html` | The whole site: content, styles and script. `CONFIG` near the top of the script holds the Google Sheet links, the catering form endpoint, Google Analytics and `SITE_URL`. |
| `images/food/` | Food photos: Most wanted, the menu board circles, a photo beside 21 dishes (`items/<dish id>.webp`) and the Fresh off the smoker strip (`ig/`). A photo saved as `images/food/<spot>.webp` shows up in that spot (the Dessert circle is still empty). |
| `images/place/` | The restaurant: murals and dining room (Our story), the painted storefront (Visit). |
| `art/` | The logo badge, the link preview image (`og-image.jpg`) and `video/`: the brisket film (1080p and 720p, WebM and MP4) plus the wings and catering clips. |
| `privacy.html` | Privacy notice. Fill in the two yellow placeholders. |
| `404.html`, `robots.txt`, `.nojekyll` | Not-found page, crawler rules, and a marker that tells GitHub Pages to serve files as they are. |

## Owners' controls

Hours, the brisket sold-out switch, announcements, prices and the four delivery app links can come from a Google Sheet
(Settings and Menu tabs) once its published CSV links are set in `CONFIG.SHEET_CSV_URLS`. Blank links mean the menu,
prices and settings bundled in `index.html` are used. Catering requests stay off until `CONFIG.CATERING_ENDPOINT` points
at a Google Apps Script web app; until then the form says nothing was sent and gives the phone number.

## Hosting

GitHub Pages, from the root of the `main` branch: https://anzumr.github.io/astoria-bbq-site/

Moving to your own domain later: add it under Settings → Pages, then replace every `https://anzumr.github.io/astoria-bbq-site/` in `index.html`,
`sitemap.xml` and `robots.txt` with the new address (link previews and search results use them).

## History

Rebuilt on 2026-12-26 from the last full preview build, after the working copy was lost with a cloud container. The
page and every photo and video match that build. Not rebuilt yet: the automated test suite, the photo and video tools,
the owner guide, the catering Apps Script and the Sheet templates.
