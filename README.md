# cadence-typing.github.io

Public website for [Cadence](https://github.com/cadence-typing/cadence), an offline, Linux-native typing trainer. Published at https://cadence-typing.github.io.

Static HTML and CSS. No build step, no framework, no script, no analytics, no third-party requests. Light and dark follow the system colour scheme.

## Files

| Path | Purpose |
|---|---|
| `index.html` | Illustrated practice screen, session timings, first-pass example, installation and verification, proof limits |
| `changelog.html` | Main changes per release; links to the full `CHANGELOG.md` and the releases page |
| `404.html` | Self-contained not-found page |
| `styles.css` | Shared stylesheet (system fonts, light and dark) |
| `brand/` | Logo mark and wordmark (light and dark SVGs), favicon, touch icon |
| `robots.txt`, `.nojekyll` | Crawl policy; disables Jekyll processing |

`install.sh` is **not** in this repo. It is authored in `cadence-typing/cadence` and copied in at deploy time.

The [session and site RFC](https://github.com/cadence-typing/cadence/blob/main/docs/rfcs/2026-12-16-session-and-site.md) tracks [site #1](https://github.com/cadence-typing/cadence-typing.github.io/issues/1). Paper, charcoal, moss and copper follow [Alder's website palette](https://github.com/alderlinux/alderlinux.github.io/blob/41a15bb/site/assets/tokens.css). [Site #3](docs/rfcs/2026-12-17-practice-tour.md) separates the illustrated terminal from the paper and pine page surfaces. The tour uses native radio controls, not a working trainer or release screenshots. `brand/morning.webp` is original Cadence artwork. Inter and JetBrains Mono are the local Writfold web subsets; both SIL Open Font Licenses ship with them in `brand/`. Check desktop and mobile in both schemes, including the expanded manual commands and the not-found page.

## How it deploys

`.github/workflows/pages.yml` runs on every push to `main`, daily (05:17 UTC) and on manual dispatch. It:

1. checks out this repo;
2. downloads `install.sh` from `https://raw.githubusercontent.com/cadence-typing/cadence/main/install.sh`, and fails the deploy if the file is missing, empty, has no shebang or does not pass `sh -n`;
3. assembles `_site/` (pages, stylesheet, brand, robots, `install.sh`);
4. uploads it with `actions/upload-pages-artifact` and deploys with `actions/deploy-pages`.

Actions are pinned to full commit SHAs with the version in a comment. In the repository settings, Pages must use "GitHub Actions" as its source.

The daily run means a change to `install.sh` on the main repo's `main` branch goes live within a day, or immediately via "Run workflow".

## Editing

Edit the HTML and CSS directly. To preview, open `index.html` in a browser or run `python3 -m http.server`. Keep the copy consistent with the README, `CHANGELOG.md` and `STATUS.md` in the main repo: do not claim more than they do.

The home page names no version: the install script and the manual commands resolve the newest release themselves. When a release is published, add its entry to `changelog.html`.
