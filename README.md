# The app's wiki

These are the pages of the app repository's GitHub wiki (https://github.com/xtermium/xtermium/wiki): Home, six guides (Installation, Usage, Security, AI agents, Customization, Development) and the sidebar. They are written here, reviewed in pull requests, and pushed to the wiki's own git repository.

GitHub creates that repository only once the first page is made in the web UI (Wiki › Create the first page, any text). After that:

```sh
git clone git@github.com:xtermium/xtermium.wiki.git /tmp/xtermium.wiki
cp wiki/*.md /tmp/xtermium.wiki/ && rm /tmp/xtermium.wiki/README.md   # not this README
cd /tmp/xtermium.wiki && git add -A && git commit -m "Update the guides" && git push
```

The wiki repository then holds exactly these pages: remove any page there that is no longer here.

The wiki is where the app's detail lives; the app's README is a light overview that links here. Facts come from the app repository (`src/`, `ui/`, `docs/`, `src/cli.rs`, Settings) and are checked in the running app where they show a command or its output (`xtermium run --until` and `--wait` work since 2026-11-07; show them only as seen working). `_redirects` sends `/docs/*` and `/wiki/*` on the site to the wiki, so nothing here is served as a page.
