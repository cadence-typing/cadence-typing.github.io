# cadence-typing.github.io

Public website for [Cadence](https://github.com/cadence-typing/cadence), an offline, Linux-native typing trainer. Published at https://cadence-typing.github.io.

Static HTML and CSS. No build step, no framework, no analytics, no third-party requests. The only script is a small inline colour-scheme toggle; the pages work without it.

## Files

| Path | Purpose |
|---|---|
| `index.html` | Overview: install command, daily session, principles, assurance, status, links |
| `changelog.html` | Development previews alpha.1 to alpha.5 |
| `404.html` | Self-contained not-found page |
| `styles.css` | Shared stylesheet (system fonts, light and dark) |
| `brand/` | Logo mark and wordmark (light and dark SVGs), favicon, touch icon |
| `robots.txt`, `.nojekyll` | Crawl policy; disables Jekyll processing |

`install.sh` is **not** in this repo. It is authored in `cadence-typing/cadence` and copied in at deploy time.

## How it deploys

`.github/workflows/pages.yml` runs on every push to `main`, daily (05:17 UTC) and on manual dispatch. It:

1. checks out this repo;
2. downloads `install.sh` from `https://raw.githubusercontent.com/cadence-typing/cadence/main/install.sh`, and fails the deploy if the file is missing, empty, has no shebang or does not pass `sh -n`;
3. assembles `_site/` (pages, stylesheet, brand, robots, `install.sh`);
4. uploads it with `actions/upload-pages-artifact` and deploys with `actions/deploy-pages`.

Actions are pinned to full commit SHAs with the version in a comment. In the repository settings, Pages must use "GitHub Actions" as its source.

The daily run means a change to `install.sh` on the main repo's `main` branch goes live within a day, or immediately via "Run workflow".

## Editing

Edit the HTML and CSS directly. To preview, open `index.html` in a browser or run `python3 -m http.server`. Keep the copy consistent with `STATUS.md` in the main repo: do not claim more than it does, and mark unfinished work as unfinished.

The terminal mocks on the home page are hand-built HTML that follow the alpha.5 screens. Update them when the real layout changes.
