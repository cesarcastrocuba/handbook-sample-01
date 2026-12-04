# Change 0011 — Edition 0.6.6 on toolkit 0.22.0

Prepared by the hub coordinator. Reviewed by a different agent. Branch `build/toolkit-0.22.0` from
`main` `bc0c529`.

## Decision

`DEC-038`: the Owner approved the toolkit, the template, both book editions, the catalog and the
portal in one pass on 2026-12-03 (hub `HUB-DEC-059`, "ok para todo"). That approval covers the tag
`v0.6.6`. No desktop Word check is required, because no PDF or Word builder changed (hub change
`0142` touches the portal card, the cover link, the chapter header, the reading stylesheet and two
reading-site scripts).

## Change

- `book.yaml`, `requirements.txt`: toolkit `0.22.0` at `15146e18a77bb97f4b2927de0c8cc356c35bb617`
  (`toolkit-v0.22.0`); profile `standard` `1.1.0` unchanged.
- `publishing/metadata.yaml` and the Document Control table: version `0.6.6` and a history row.
- `README.md`, `PROJECT_STATUS.md`, `CHANGELOG.md`, `DECISIONS.md` and the docs that state the pin.
  `PROJECT_STATUS.md` also records `v0.6.5` as published.
- No manuscript content change apart from the Document Control table.

## Known gaps

- The title-page heading-level jump (`h2` to `h4`) stays for a later edition with the Owner's Word
  check.

## Verification

CI runs `make full` and the artifact build on this branch; the results are reported with the pull
request. The release workflow runs after the merge.
