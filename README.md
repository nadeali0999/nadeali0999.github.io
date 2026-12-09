# nadeali0999.github.io

Personal portfolio of Nad E Ali Naqvi, live at **https://nadeali0999.github.io**.

It is a static site (one `index.html`, no build step) served by GitHub Pages from the `main` branch, root folder. Every push to `main` redeploys it in about a minute.

## What's in here

| File | What it is |
| --- | --- |
| `index.html` | The whole site: HTML, CSS and JavaScript |
| `Nad_E_Ali_Naqvi.pdf` | The CV behind the "Download CV" button |
| `me.jpg` | Profile photo |
| `img/` | Project screenshots |
| `favicon.ico`, `favicon-*.png`, `icon-192.png`, `apple-touch-icon.png` | Browser tab and home-screen icons |
| `.nojekyll` | Tells GitHub Pages to serve the files as-is |

## Updating the CV

1. Export the new CV as a PDF named exactly `Nad_E_Ali_Naqvi.pdf` (same capitals and underscores) and copy it over the old one in this folder. If the name doesn't match, the "Download CV" button hides itself.
2. Commit and push:

   ```powershell
   git add Nad_E_Ali_Naqvi.pdf
   git commit -m "Update CV"
   git push
   ```

3. Wait about a minute, then check https://nadeali0999.github.io/Nad_E_Ali_Naqvi.pdf in an Incognito window (or press Ctrl+Shift+R). GitHub caches files for about 10 minutes, so a normal window may briefly show the old one.

Optional, to make sure no one gets a cached copy: in `index.html`, under the `EDIT YOUR LINKS HERE` comment, change the `cv:` entry to `cv:"Nad_E_Ali_Naqvi.pdf?v=2"` and raise the number on each update. The downloaded file is still named `Nad_E_Ali_Naqvi.pdf`.

## Other updates

- **Links** (LinkedIn, GitHub, CV, photo): the `LINKS` block under `EDIT YOUR LINKS HERE` in `index.html`. Leave a value as `""` to hide that link.
- **Projects** (titles, text, links, screenshots): the `projects` list further down in `index.html`. Put screenshots in `img/`.
- **Photo**: replace `me.jpg` (a square image works best).
- **Favicon**: replace the icon files listed above, then bump the `?v=` number on the icon `<link>` tags in the `<head>` of `index.html` so browsers pick up the new icon.

After any change:

```powershell
git add -A
git commit -m "Describe the change"
git push
```
