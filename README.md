# sailors.media

SSL Gold Cup Rio 2026 asset distribution: one site with two separate collections.

```
/                 landing page (index.html) – links to the collections and rounds
/media/<round>/   Media collection (press and media partners)
/teams/<round>/   Teams collection (the teams)
```

Media and Teams share no code: each folder has its own `app.js`, `app.css`,
`pages/` (one JSON per round: title, colours, groups, sections) and `data/`
(static backup copies of the file lists).

## Where the file lists come from

Each collection has its own Google Apps Script web app that scans Google Drive
(folder settings in its `Config.gs`):

- Media: "SSL Gold Cup Media Index"
- Teams: "SSL Gold Cup Team Files Index"

The script URL is the `dataUrl` in each `pages/<round>.json`.

## New round

1. Add the round in the collection's Apps Script `Config.gs` (folders, groups).
2. Add `<collection>/pages/<collection>-<round>.json` (copy the previous round,
   change title, colours, groups and folder IDs).
3. Add `<collection>/<round>/index.html` (copy a stub, change `window.PAGE`).
4. Point `<collection>/index.html` and the landing page to the new round.

## Static backups

`.github/workflows/snapshot.yml` refreshes `media/data/*.b64` and
`teams/data/*.b64` every hour. The pages fall back to them when the live list
is unavailable.
