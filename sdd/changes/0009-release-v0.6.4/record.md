# Change 0009 — Edition 0.6.4 on toolkit 0.20.0

Prepared by the hub coordinator. Reviewed by a different agent. Branch `build/toolkit-0.20.0` from
`main` `7b11bdf`.

## Decision

`DEC-036`: the Owner approved the toolkit, the template and both book editions on 2026-12-03 (hub
`HUB-DEC-055`). That approval covers the tag `v0.6.4`. No desktop Word check is required, because no
PDF or Word builder changed (hub change `0137`: the sample DOCX built by hub PR 211's CI differs from
`v0.6.3` only in the edition table's version and status text).

## Change

- `book.yaml`, `requirements.txt`: toolkit `0.20.0` at `3c2c87287e5f689f82c27c51f4594712e04e114a`
  (`toolkit-v0.20.0`); profile `standard` `1.1.0` unchanged.
- `publishing/metadata.yaml` and the Document Control table: version `0.6.4` and a history row.
- `README.md`, `PROJECT_STATUS.md`, `CHANGELOG.md`, `DECISIONS.md` and the docs that state the pin.
  `PROJECT_STATUS.md` also records `v0.6.3` as published.
- No manuscript content change apart from the Document Control table.
- The `publishing/_quarto.yml` navbar keeps its `Source` item; toolkit `0.20.0` turns it into the
  single repository link with the star count at build time.

## Known gaps

- The hub audit (change `0136`) found a heading-level jump on the title page (`h2` to `h4`). Fixing
  it changes the Word and PDF editions, so it is left for a later edition with the Owner's Word check.

## Verification

CI runs `make full` and the artifact build on this branch; the results are reported with the pull
request. The release workflow runs after the merge and the tag.
