# Recipe Cards PWA

Standalone installable web app of Sugetha's combined Recipe Cards
(867 cards: Other foods 616, Pasta 198, Breakfast 35, Side dish 18).

## Publish on GitHub Pages
Put these files at the root of a GitHub repo (or a `docs/` folder),
then enable Settings → Pages → Deploy from branch. All paths are
relative, so a project site under `/<repo>/` works.

## Install on iPhone
Open the Pages URL in Safari → Share → Add to Home Screen.
It installs full-screen as "Recipes" and works offline after first load.

## Daily update
1. Update `../food-and-pastas-cards.json` with new cards.
2. Run `python3 generate_data.py` to regenerate `data.js`.
3. Commit and push. The service worker is network-first for
   HTML/data, so the installed app picks up new cards on next launch;
   bump `CACHE_VERSION` in `sw.js` only when the app shell changes.
