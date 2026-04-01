# Paper To Repo Workflow

## Goal

Turn a physical sketch into a clean, attributable PronunCo clinic asset.

## Recommended capture workflow

1. Draw the target on paper.
2. Photograph or scan it at high resolution.
3. Save the raw capture with a stable filename like:
   - `2026-04-02_en-us-r-vs-l_raw-01.jpg`
4. Straighten, crop, and adjust contrast.
5. Create a clean final output:
   - `SVG` if the drawing becomes a simplified vector
   - `PNG` if the texture of ink and paper is part of the intended look
6. Add or update the `asset.json` manifest.
7. Update the contributor registry if this is a new artist.
8. Commit the change in `draft` or `review` status.
9. After review, switch to `public`.

## Practical recommendation

For brush and rice-paper work:
- keep the raw photo in an offline archive or a draft branch
- export a cleaned public-facing version for the main asset folder
- do not make the runtime UI depend on huge raw scans

## Suggested naming convention

- language first: `en-us`, `ko-kr`, `zh-cn`
- then contrast or sound family: `r-vs-l`, `aspiration`, `strong-r`
- then concrete file role: `sagittal-r.svg`, `airflow-note.svg`, `thumb.svg`

## Review checklist

- Is the shape readable at clinic-card size?
- Is the pedagogical contrast obvious?
- Is the asset original rather than derivative?
- Are ownership and credit fields filled in?
- Does the drawing help more than it decorates?
