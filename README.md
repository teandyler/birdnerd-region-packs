# Bird Nerd — region packs

Downloadable pack archives (bird data + media) for the **Bird Nerd** iOS app.

The app bundles the **Core** pack and downloads regional add-ons from the releases here, so
users only carry the birds for the regions they bird. This repo is public purely so the app
can fetch the archives without authentication; the app source lives in a separate private repo.

## Releases

Each release (e.g. `packs-v1`) hosts:

- `core-v1.zip` — Core pack (widespread species)
- `mountain-west-v1.zip` — Mountain West regional add-on
- `packs-index.json` — the pack index the app reads (ids, versions, sizes, archive URLs)

Each `<pack>-v<version>.zip` contains a `manifest.json` (per-species data, traits, ranges, GBIF
contours) plus a `media/` folder of photos and call recordings.

## How these are built

Archives are generated from the private app repo by `tools/native/build-packs.mjs` and uploaded
here by `tools/native/publish-packs.mjs`. Do not edit release assets by hand.
