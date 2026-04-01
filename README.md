# PronunCo Articulation Assets

This repo stores original articulation drawings and clinic visual assets for PronunCo.

## What lives here

- original mouth / tongue diagrams
- per-asset manifests with provenance and ownership
- contributor registry entries
- workflow notes for turning paper sketches into public clinic visuals

## Why this repo exists

These assets behave like source content, not application code.
They need:
- clear attribution
- clear ownership
- version history
- a place for artist and teacher contributions that is separate from the main app repo

## Current sample assets

- `assets/en-us/r-vs-l/`
- `assets/ko-kr/b-vs-p/`

## Paper-to-repo workflow

1. Draw the sound target on paper.
2. Photograph or scan it in good light.
3. Add the raw capture to a dated draft folder or keep it in your offline archive.
4. Crop and straighten the image.
5. Create a clean final asset in SVG or high-quality PNG.
6. Fill in `asset.json` with provenance, artist, and ownership fields.
7. Update `manifests/assets.index.json` and `manifests/contributors.index.json` if needed.
8. Open a PR for review.
9. After review, switch the asset status to `public`.

See [notes/workflow/PAPER_TO_REPO_WORKFLOW.md](notes/workflow/PAPER_TO_REPO_WORKFLOW.md) for the detailed version.

## Repo structure

```text
repo-root/
├── pronunco.repo.json
├── README.md
├── manifests/
│   ├── assets.index.json
│   └── contributors.index.json
├── assets/
│   ├── en-us/
│   │   └── r-vs-l/
│   └── ko-kr/
│       └── b-vs-p/
├── notes/
│   └── workflow/
└── licenses/
    └── CONTRIBUTOR_TERMS.md
```

## Rights

Only original or explicitly licensed work should be committed here.
Attribution is required, but attribution alone is not enough. Each asset also needs a clear permission record describing what PronunCo may do with it.
