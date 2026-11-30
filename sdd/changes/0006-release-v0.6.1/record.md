# Prepare sample v0.6.1

Prepare the corrective edition with toolkit 0.17.0, standard profile 1.1.0 and edition 0.6.1
under `DEC-033` (Proposed). Preparation only: no tag, release or deployment. `v0.6.0` is the latest
published release (2026-11-27, tag `145f0cb`, seven assets); `0.6.1` is the next edition.

## Scope

- Baseline: `145f0cbf77955da89c45c9d1fd599453ae3203bb` (`origin/main`, merge of PR 34).
- `requirements.txt` and `book.yaml` pin toolkit 0.17.0 at the full approved hub commit
  `8b946724ebf3b5631f9dfac1cb39bdae80d11e3f` (tag `toolkit-v0.17.0`, approved by the Owner).
- `publishing/metadata.yaml` prepares version 0.6.1, status `Prepared — not published`,
  `build_status: prepared`.
- `manuscript/front-matter/title.qmd`: the book-owned Document Control `Version` row is `0.6.1`;
  the version history gains `0.6.1 | November 2026 | Reading-site phone tables and search metadata
  (toolkit 0.17.0)`. No prose change.
- `DECISIONS.md`: `DEC-032` is Approved (its edition `v0.6.0` published on 2026-11-27); `DEC-033`
  is Proposed and awaits the Owner.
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

A fresh venv at `/tmp/opencode/book-017-venv` installed `requirements.txt` from the committed pin and
reported `handbook-toolkit 0.17.0`.

| Command | Result |
| --- | --- |
| `make check` | 16 tests OK; repository check OK (106 links); `validate-book book.yaml` OK |
| `make full` | 16 tests OK; descriptor, reading order, references and all eight chapters and three appendices OK |
| `make build OUTPUT=/tmp/opencode/book-017-build` | seven-file set, version `0.6.1`; 18 HTML pages; PDF 62 A4 pages; DOCX 1,296,081 B |
| external helper `/home/ubuntu/ch7-recovery/audit/word_wrap_audit.py book.docx .../fonts/inter` (not in the repository) | text width 470.6 pt; 2,457 words checked; **0 split words** |
| sitemap | 18 `<url>` entries and 18 `<lastmod>` values (6 distinct source dates) |
| index meta description | 86 characters, the catalog summary; Chapter 1 is 152 characters |

The reading site carries the 0.17.0 metadata: `index.html` has `og:url` equal to the canonical
`https://cesarcastrocuba.github.io/handbook-sample-01/`, `og:type=book`, the 1200 × 630 card and
`Book`/`Person` JSON-LD; every page has a description and the sitemap has one `lastmod` per URL.
No `publishing/metadata.yaml` SEO field was needed: the build derives the page descriptions, card,
Open Graph/Twitter tags, JSON-LD and sitemap dates. No publication date is declared.

Against the published `v0.6.0` assets, the PDF and Word editions add the `0.6.1` version strings and
the new version-history row; the Markdown edition also changes its `Commit` header to the build
commit. No other content changes; the hub reviews of changes `0097` and `0099` measured the print and
Markdown payloads unchanged apart from these edition fields.

## CI evidence

Code head `42c0271bd3efdc39cd651ecbb7ffa5e509138ccf` passed the sample CI run
`46365488300` (`Fast checks`, 1m48s); the pull-request run `46365517785` also passed. The commit
that records this evidence is documentation only and changes no toolkit, workflow or manuscript
file.

## Out of scope

No tag, release or Pages deployment. `DEC-033` remains Proposed until the Owner checks the
CI-built DOCX in desktop Word and approves the edition tag.
