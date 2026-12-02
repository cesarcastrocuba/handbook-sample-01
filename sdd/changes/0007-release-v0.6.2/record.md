# Change 0007 — Edition 0.6.2 on toolkit 0.18.0

Prepared by the hub coordinator (the OpenCode workers were out of credit). Reviewed by a different
agent. Branch `build/toolkit-0.18.0` from `main` `3220ba5`.

## Decision

`DEC-034`: the Owner chose new editions of both books on toolkit `0.18.0` on 2026-12-02 (hub
`HUB-DEC-051`). The tag `v0.6.2` still needs the Owner's approval. No desktop Word check is required
because no print or Markdown builder changed (hub change `0124`).

## Changes

- `requirements.txt`, `book.yaml`: toolkit `0.18.0`, commit `76e6cbdefc73d6b521a79d79c3e5836f15bd3a86`
  (tag `toolkit-v0.18.0`); profile stays `1.1.0`.
- `publishing/metadata.yaml`: version `0.6.2`.
- `manuscript/front-matter/title.qmd`: Version `0.6.2` and the `0.6.2` version-history row. No other
  manuscript change.
- `DECISIONS.md`: `DEC-034`; `DEC-033` marked Approved (published 2026-11-30).
- `PROJECT_STATUS.md`, `CHANGELOG.md`, `README.md` and the pin statements under `docs/`: the new pin,
  with `v0.6.1` (run `46411300862`, from `3220ba5`, listed by hub PR 174) as the published edition.

## Evidence

| Command | Result |
| --- | --- |
| `pip install -r requirements.txt` in a fresh venv | `handbook-toolkit 0.18.0` |
| `make full` | exit 0 |
| Pull request CI | green on the pull request head |

The upgrade from `0.17.0` also brings the `0.17.1` overflow-only table focus (hub change `0104`).
