# Handoff

Last updated: 2026-12-28

## Where things stand

- `main` holds seven recorded sites, nine unverified candidates and 20 site
  photos. The README was rewritten to match that data.
- The map is a static page (`index.html`, `app.js`, `styles.css`) with no build
  step. No hosted copy was found. The README says how to run it.
- `main` has no automated tests.

## When the data changes

The README repeats site names, capacities, years, statuses and counts from
`data/`. Update it in the same pull request as the data.

## Known problems

- The project has no web page. Its old one,
  `https://josiahwilson.me/projects/openwatertowers/`, returns 404 (seen
  2026-12-28), so the link was removed from the README. The website field in the
  repository's About box also held it on that date and should be cleared there.
  Put the address back if the page returns.
- `assets/current-preview.png` and `assets/current-preview-mobile.png` show an
  early version with one site and an old project name. The README does not use
  them. Retake them before using them.
- The seven photos named `2026-06-30` (Hope Avenue and North Postfalls) have an
  embedded capture date of 2026-06-29, while the records say 2026-06-30.
- `data/sources.json` lists the 2014 water demand report as live. It is the only
  document behind Hope Avenue's 1 million gallons, and the unmerged branch below
  recorded it as returning 404 on 2026-08-21.
- The map legend calls every candidate an "OSM candidate", but four of the nine
  did not come from OpenStreetMap. It also lists a service area that is not drawn.
- The site photos need a check against the photo rules in `CONTRIBUTING.md`.

## Unmerged work

The branch `codex/mac-sync-2026-10-20/history/open-water-towers/main` has
changes that are not on `main`: a test file, license labels on each candidate
with a matching `DATA_LICENSE.md`, updated link statuses for two sources, a map
tile address fix and better marker labels for screen readers. Bring these over as
small pull requests, with the tests last, because two of them check the other
changes. Do not merge the branch whole. It also has an older README that
conflicts with this one, and working notes that don't belong on `main`.

## Open research

Each record in `data/towers.geojson` has an `openQuestions` list. The most
useful next step is a City source newer than 2018 for the Ford Rock Tank and
the Reilly Reservoirs.
