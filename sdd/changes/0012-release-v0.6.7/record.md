# Change 0012 — Edition 0.6.7 on toolkit 0.22.1

Prepared by the hub coordinator. Reviewed by a different agent. Branch `build/toolkit-0.22.1` from
`main` `f656500`.

## Decision

`DEC-039`: the Owner approved the toolkit, the template, both book editions, the catalog and the
portal in one pass on 2026-12-04 (hub `HUB-DEC-060`, "Dale caña"). That approval covers the tag
`v0.6.7`. No desktop Word check is required, because no PDF or Word builder changed (hub change
`0145` touches the chapter header markup and the reading stylesheet only).

## Change

- Toolkit `0.22.1` at hub release merge `e6b83b6`, commit `e6b83b6322ad88dfcc1a643716eca992d68c9524`
  (`toolkit-v0.22.1`); profile `standard` `1.1.0` unchanged.
- Edition `0.6.7` in `publishing/metadata.yaml` and the title page revision table.
- `CHANGELOG.md`, `DECISIONS.md` (`DEC-039`), `PROJECT_STATUS.md` (also records `v0.6.6` as
  published) and the docs that state the pin.

## Known gaps

- The reading-site fix is checked by the hub test and by opening a chapter from a search whose word
  appears in the "Use this chapter when" list after the release.

## Verification

CI runs `make full` and the artifact build on this branch; the results are reported with the pull
request. The release workflow runs after the merge.

## Publication

- Tag `v0.6.7` at `f6a5f84` (PR 41). Release run `47415807348` succeeded on 2026-12-04 with seven
  assets; the release is marked latest.
- Hub catalog PR 227 (merge `4be6a40`) lists it; hub portal run 47440071396 passed build, deploy and
  verify, and the live portal shows `v0.6.7`.
- The known gap is closed: a live audit of every reading-site page at 390 and 1280 px with the
  searches `archi` and `use` found no highlight that breaks the "Use this chapter when" list.
