# Prepare sample v0.6.1

Prepare the corrective edition with toolkit 0.17.0, standard profile 1.1.0 and edition 0.6.1
under `DEC-033` (Proposed). Preparation only: no tag, release or deployment. It supersedes the
unshipped 0.6.0 preparation; `v0.5.2` remains the latest published release.

## Scope

- Baseline: `145f0cbf77955da89c45c9d1fd599453ae3203bb` (`origin/main`, merge of PR 34).
- `requirements.txt` and `book.yaml` pin toolkit 0.17.0 at the full approved hub commit
  `8b946724ebf3b5631f9dfac1cb39bdae80d11e3f` (tag `toolkit-v0.17.0`, approved by the Owner).
- `publishing/metadata.yaml` prepares version 0.6.1, status `Prepared — not published`,
  `build_status: prepared`.
- `manuscript/front-matter/title.qmd`: the book-owned Document Control `Version` row is `0.6.1`;
  the version history gains `0.6.1 | November 2026 | Reading-site phone tables and search metadata
  (toolkit 0.17.0)`. No prose change.
- `DECISIONS.md`: `DEC-032` is superseded before approval; `DEC-033` is Proposed and awaits the
  Owner.
- `PROJECT_STATUS.md`, `CHANGELOG.md`, `README.md` and the current pin documentation describe the
  new preparation; historical release records are unchanged.
- No `publishing/metadata.yaml` SEO fields are needed: the 0.17.0 reading-site build derives every
  page description, the social card, Open Graph/Twitter metadata, JSON-LD and the sitemap
  `lastmod`; no publication date is declared.
- `release.yml` already matches the 0.17.0 template (`fetch-depth: 0`, build-time star count,
  optional book-owned extras, deployed-site check); no step is added.

## Files

- `requirements.txt`, `book.yaml`
- `publishing/metadata.yaml`
- `manuscript/front-matter/title.qmd`
- `DECISIONS.md`, `PROJECT_STATUS.md`, `CHANGELOG.md`
- `README.md`, `docs/setup.md`, `docs/build/pipeline-spec.md`,
  `docs/integration/pinned-toolkit.md`, `docs/editorial/brief.md`,
  `docs/editorial/profile.md`, `docs/editorial/approval-record.md`
- `sdd/changes/0006-release-v0.6.1/record.md`

## Checks

TO FILL: fresh venv install, make check, make full, build evidence.

## Out of scope

No tag, release or Pages deployment. `DEC-033` remains Proposed until the Owner checks the
CI-built DOCX in desktop Word and approves the edition tag.
