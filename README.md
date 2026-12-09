# Copilot Compass

A Flask-based guide to GitHub Copilot features, best practices, customization, and usage tips. Updates are collected from the official GitHub Blog and GitHub Changelog feeds.

## Run locally

Use Python 3.10 or later, preferably in a virtual environment. From the repository root:

```sh
python -m pip install -r requirements.txt
python app.py
```

Open <http://127.0.0.1:5000>. The built-in server runs in debug mode and is intended for local development.

## Endpoints

- `/`: the guide.
- `/api/updates`: cached feed items, update time, and source-error information.
- `/api/health`: application health response.

Fetching updates requires internet access. Check `stale` and `source_errors` in the updates response when feed retrieval fails.

## Static build

```sh
python scripts/build_pages.py
```

The build writes the page, assets, and an `updates.json` snapshot to `_site/`. Unlike the Flask endpoint, that snapshot changes only when the static site is rebuilt.

Page templates are in `templates/`; styles and browser assets are in `static/`.
