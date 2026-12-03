# Change 0010 — Edition 0.6.5 on toolkit 0.21.0

Prepared by the hub coordinator. Reviewed by a different agent. Branch `build/toolkit-0.21.0` from
`main` `6ba45ee`.

## Decision

`DEC-037`: the Owner asked on 2026-12-03 to publish the toolkit, the template, both book editions,
the catalog and the portal in one pass (hub `HUB-DEC-057`, "todo a la vez"). That approval covers
the tag `v0.6.5`. No desktop Word check is required, because no PDF or Word builder changed (hub
change `0139` touches only the reading-site stylesheet, the search script, the sidebar state and the
portal card).

## Change

- `book.yaml`, `requirements.txt`: toolkit `0.21.0` at `745a09992be9c187b6b6a5e5e26c0b097a1d395e`
  (`toolkit-v0.21.0`); profile `standard` `1.1.0` unchanged.
- `publishing/metadata.yaml` and the Document Control table: version `0.6.5` and a history row.
- `README.md`, `PROJECT_STATUS.md`, `CHANGELOG.md`, `DECISIONS.md` and the docs that state the pin.
  `PROJECT_STATUS.md` also records `v0.6.4` as published.
- No manuscript content change apart from the Document Control table.

## Known gaps

- The title-page heading-level jump (`h2` to `h4`) from the hub audit (change `0136`) is still left
  for a later edition with the Owner's Word check.

## Verification

CI runs `make full` and the artifact build on this branch; the results are reported with the pull
request. The release workflow runs after the merge.
