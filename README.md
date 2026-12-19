# Ehsan Saboohi — Personal Archive

A bilingual, image-led personal archive for music collections, recorded works, writings, plays, video archives and professional credits.

## Deploy with GitHub Pages

1. Extract the complete ZIP archive.
2. Upload the contents of this folder to the root of your GitHub repository.
3. In **Settings → Pages**, select deployment from the `main` branch and `/ (root)`.
4. Open the published Pages URL.

Keep the directory structure intact. The website loads its records from `data/manifest.json`; the manifest points to the JSON files in `data/`. The public page will not load correctly if `index.html`, `assets/`, or `data/` is moved independently.

## Data structure

- `data/releases.json` — recorded releases and tracklists
- `data/collections.json` — collection groupings and their release relationships
- `data/credits.json` — professional credit views and collaborator data
- `data/bibliography.json` — writings and bibliographic records
- `data/plays.json` — dramatic works and recorded interpretations
- `data/playlists.json` — YouTube playlists
- `data/profiles.json` — public platform and archive profiles
- `data/manifest.json` — data-file entry point

All public browsing, filtering and navigation is rendered from these data files. Update the JSON records while preserving IDs and references.
