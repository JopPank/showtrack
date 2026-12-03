# ShowTrack TV tracker

A responsive TV watchlist hosted as a static GitHub Pages site.

## Features

- Search shows through the TVMaze API.
- Sort show titles A–Z or Z–A with a toggle.
- Track watched episodes, undo progress, or mark one selected season watched.
- Marking a season affects only that season; episodes in other seasons stay unchanged.
- Refresh a show for newly added episodes.
- Filter shows into Watching, Up to Date / Completed, and All.
- Export and import the watchlist as JSON.
- Store progress locally in the browser.

## Run locally

Open `index.html` in a browser. The app uses TVMaze directly and requires an
internet connection for search and episode refresh.

## Publish with GitHub Pages

The live app is published from the `main` branch of the `JopPank/showtrack`
repository. To change the site, edit `index.html`, then commit and push the
change to `main`. GitHub Pages deploys the update to the same URL.

The watchlist is stored in each browser's local storage; use **Export JSON**
and **Import JSON** to copy it between devices. The app code and watchlist data
are separate; pushing code does not upload your watchlist.
