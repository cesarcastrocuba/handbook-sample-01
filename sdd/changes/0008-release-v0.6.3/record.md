# Change 0008 — Edition 0.6.3 on toolkit 0.19.0

Prepared by the hub coordinator. Reviewed by a different agent. Branch `build/toolkit-0.19.0` from
`main` `5e313fb`.

## Decision

`DEC-035`: the Owner asked on 2026-12-02 to publish the toolkit and the books (hub `HUB-DEC-052`).
That request approves the tag `v0.6.3`. No desktop Word check is required, because no PDF or Word
builder changed (hub change `0134`: the sample DOCX built on the release candidate differs from
`v0.6.2` only in the edition table's version and status text).

## Change

- `book.yaml`, `requirements.txt`: toolkit `0.19.0` at `1b13cf321a15efd18ae80182e4185727611d3b33`
  (`toolkit-v0.19.0`); profile `standard` `1.1.0` unchanged.
- `publishing/metadata.yaml` and the Document Control table: version `0.6.3` and a history row.
- `README.md`, `PROJECT_STATUS.md`, `CHANGELOG.md`, `DECISIONS.md` and the docs that state the pin.
  `PROJECT_STATUS.md` also records `v0.6.2` as published.
- No manuscript content change apart from the Document Control table.

## Verification

CI runs `make full` and the artifact build on this branch; the results are reported with the pull
request. The release workflow runs after the merge and the tag.
