# Pinned toolkit integration

| Field | Value |
| --- | --- |
| Status | Current — toolkit pin below |
| Toolkit source | `https://github.com/cesarcastrocuba/handbookforge.git` (HandbookForge; the toolkit lived in `handbooks-hub` up to 0.23.1) |
| Full commit SHA | `edcdb42da2e83fbe219adaa43e76f60d91875c0c` (HandbookForge tag `v0.27.0`; package `handbookforge` since 0.26.0, HF-DEC-002) |
| Toolkit version | `0.27.0` |
| Install mode | Direct Git requirement, non-editable, from the repository root |
| Profile reference | `standard` `1.1.0` — current packaged release; preserves the approved `0.2.0` rules |

## 1. Metadata sources

- `book.yaml` is the book descriptor consumed by the toolkit. It records the toolkit version, profile reference, manuscript root, reading order, licensing and catalog metadata.
- `requirements.txt` is the only install source. It pins the public HandbookForge repository to the full commit SHA above and installs it as a normal package.
- `publishing/metadata.yaml` remains provisional publication metadata. It does not replace `book.yaml` and is not consumed by the toolkit yet.
- The editorial contract lives in `docs/editorial/brief.md`, `outline.md`, `profile.md` and `gates.json`.

No toolkit scripts, schemas or profile files are copied into this repository. Installation does not read a parent checkout and is not editable.

## 2. Profile dependency

`book.yaml` references `standard` `1.1.0`, the current approved and packaged profile. Toolkit `0.27.0` ships the `1.0.0` and `1.1.0` snapshots; `0.17.0` added the whole-word phone-table reading site and the per-page search and social metadata, `0.18.0` added the theme switch, search palette, sidebar with reading progress, phone bars, page transition and chapter headers, `0.19.0` writes the phone bars and sidebar into the HTML at build time, keeps them still during page transitions, and adds the one-column chapter header and the search palette on the shared scale, `0.20.0` adds the accessibility floor (contrast, text size, targets, keyboard), the offline HTML edition, one repository link with the star count and navbar icons, `0.21.0` keeps search highlights and excerpts in whole words, ends each page with less empty space, rounds phone tables without a band and opens the first sidebar section on the cover, and `0.22.1` starts reading at the Introduction, adds the phone section dots and keeps every section visible after a jump. Profile `1.1.0` keeps every approved `0.2.0` rule, relaxes the appendix and qualified-callout rules, and adds the explicit validation classification. Profiles remain installed toolkit resources; this book does not copy them.

The installed toolkit comes from the commit above and provides `build-book` with staged render resources, the Markdown edition, manifest and checksum verification. It writes publication manifest schema `1.1`, which lists five artifacts (`html`, `pdf`, `docx`, `markdown`, `source`); schema `1.0` with four artifacts stays valid for earlier releases. This book is `status: active`.

- The fast check validates only the descriptor and reading order; full checks validate chapters against an explicit packaged profile.
- The fast check does not validate profile conformance by itself.

If the approved profile changes, `book.yaml` must be updated before the next gate that depends on it.

## 3. Checks

```sh
make test          # local gate-policy tests, standard library only
make check         # tests, local repository checks and fast validate-book
make full          # descriptor, reading order, references and all chapters
```

`make check` requires the pinned toolkit to be installed:

```sh
python3 -m pip install -r requirements.txt
```

The fast `handbookforge validate-book book.yaml` check verifies the descriptor schema, the manuscript root, and the reading order. `make full` adds reference validation and `validate-manuscript` for every chapter. Artifact validation is still separate.

## 4. Limits

- All eight chapters and three appendices are present. `make full` passes descriptor, reading order, references and chapter validation.
- No artifact is committed. Releases and the Pages site are produced by the manual release workflow. Current release state is in [`PROJECT_STATUS.md`](../../PROJECT_STATUS.md).
- Profile `1.1.0` is the current packaged release, preserves the approved `0.2.0` rules and relaxes the appendix and qualified-callout rules; `make full` resolves the profile version from `book.yaml`.
- CI proves installation and the fast check from a clean GitHub runner. It does not prove publication readiness.

## 5. CI

The workflow installs `requirements.txt` on a clean runner and runs `make check`. It triggers on pushes to `main` and `feat/**`, on pull requests, and via `workflow_dispatch`, so the integration branch can be verified without merging.
