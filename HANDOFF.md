# Handoff

Last updated: 2026-12-28

## Where things stand

- `main` holds seven recorded sites, nine unverified candidates and 20 site
  photos. The README was rewritten to match that data.
- The map is a static page (`index.html`, `app.js`, `styles.css`) with no build
  step. It is not hosted anywhere. The README says how to run it.
- `main` has no automated tests.

## When the data changes

The README repeats site names, capacities, years, statuses and counts from
`data/`. Update it in the same pull request as the data.

## Known problems

- The repository's website link points to a project page that returns 404 (seen
  2026-12-28). The link was removed from the README. The repository setting
  still has it.
- `assets/current-preview.png` and `assets/current-preview-mobile.png` show an
  early version with one site and an old project name. The README does not use
  them. Retake them before using them.
- The seven photos named `2026-06-30` (Hope Avenue and North Postfalls) have an
  embedded capture date of 2026-06-29, while the records say 2026-06-30.

## Unmerged work

The branch `codex/mac-sync-2026-10-20/history/open-water-towers/main` has
changes that are not on `main`: a test file, license labels on each candidate,
updated link statuses for two sources, a map tile address fix and better marker
labels for screen readers. Bring these over as small pull requests. Do not
merge the branch whole.

## Open research

Each record in `data/towers.geojson` has an `openQuestions` list. The most
useful next step is a City source newer than 2018 for the Ford Rock Tank and
the Reilly Reservoirs.
