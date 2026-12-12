# Project status

This file is the only source of current status. Decisions live in [`DECISIONS.md`](DECISIONS.md); scope lives in the [editorial brief](docs/editorial/brief.md) and [outline](docs/editorial/outline.md).

## Phase

Published and in maintenance. Gates 1, 2 and 3 are approved. `v0.6.8` is the latest published release: Introduction, Chapters 1–8, Appendices A–C and References. It was published on 2026-12-05 by run `47579418490` from commit `7491325` (PR 43), with seven assets, and the hub catalog lists it (hub PR 229, `DEC-040`).

## Gates

| Gate | State | Evidence |
| --- | --- | --- |
| 1 — editorial brief | **Approved**, 2026-11-06 | [`docs/editorial/brief.md`](docs/editorial/brief.md) |
| 2 — outline | **Approved**, 2026-11-06 | [`docs/editorial/outline.md`](docs/editorial/outline.md) |
| 3 — pilot section | **Approved**, 2026-11-06 (delegated owner, `HUB-DEC-016`) | [`manuscript/chapters/ch02-editorial-contract.qmd`](manuscript/chapters/ch02-editorial-contract.qmd) and its [scope proposal](sdd/changes/0003-pilot-2-2/scope.md) |

Gate state is machine-readable in [`docs/editorial/gates.json`](docs/editorial/gates.json) and explained in [`docs/editorial/gates.md`](docs/editorial/gates.md). The owner statement and approved scope are in the [approval record](docs/editorial/approval-record.md). Gate 3 approves written work; it is not a precondition for writing the pilot. Gate values are a recorded assertion kept in step with owner decisions, not proof of authorization.

## Current state

- `main` pins HandbookForge `0.34.0` (`21db683`) and CoreForge `0.16.0`; no edition has been released since `v0.7.0`.
- `v0.7.0` is published (`DEC-043`): toolkit `0.25.0` from HandbookForge. The handbook becomes HandbookForge's example (its Examples page) and leaves the Handbook Hub library catalog (hub `HUB-DEC-066`); the navbar links to the HandbookForge site. Released on 2026-12-10.
- `v0.6.10` is prepared (`DEC-042`): toolkit `0.23.1` (GitHub edition contents as bullets) and the lifecycle figure on a white background. The Owner approved its release on 2026-12-09 (hub `HUB-DEC-065`).
- `v0.6.9` was prepared (`DEC-041`): toolkit `0.23.0`, whose release workflow also publishes the GitHub edition on the `read` branch. The Owner approved its tag on 2026-12-09 (hub `HUB-DEC-063`).
- `v0.6.8` is published as the current edition (run `47579418490` from `7491325`, hub catalog PR 229), after the Owner's desktop Word check and tag approval on 2026-12-05. It keeps toolkit `0.22.1` and makes the Document Control subsections level-2 headings, so the heading outline skips no level (`DEC-040`).
- `v0.6.7` was published by run `47415807348` from `f6a5f84` and listed by hub catalog PR 227. It pins toolkit `0.22.1` at hub release merge `e6b83b6` (tag `toolkit-v0.22.1` approved by the Owner), commit `e6b83b6322ad88dfcc1a643716eca992d68c9524`, and standard profile `1.1.0`; a search result that marks a word in a chapter's "Use this chapter when" list keeps the list on its lines.
- `v0.6.6` remains published as the previous edition (run `47233607936`, hub catalog PR 223). It pins toolkit 0.22.0 at hub release merge `15146e1` (tag `toolkit-v0.22.0` approved by the Owner), commit `15146e18a77bb97f4b2927de0c8cc356c35bb617`, and standard profile `1.1.0`; the reading site opens Start reading at the Introduction, shows the chapter sections as numbered dots under the phone top bar, and keeps every section visible after a section link. No PDF or Word builder changed; the book-owned Document Control table shows `0.6.6` and a version-history row. The Owner approved this edition on 2026-12-03 (hub `HUB-DEC-059`, `DEC-038`).
- `v0.6.5` was published before it. It pins toolkit 0.21.0 at hub release merge `745a099` (tag `toolkit-v0.21.0` approved by the Owner), commit `745a09992be9c187b6b6a5e5e26c0b097a1d395e`, and standard profile `1.1.0`; the reading site keeps search highlights and excerpts in whole words, rounds phone tables without a band under the last row, ends each page with less empty space and opens the first sidebar section on the cover. No PDF or Word builder changed; the book-owned Document Control table shows `0.6.5` and a version-history row. The Owner approved this edition on 2026-12-03 (hub `HUB-DEC-057`, `DEC-037`). It was published on 2026-12-03 by run `47199770748` from `bc0c529` (sample PR 39) with seven assets; the hub catalog lists it (hub PR 219).
- `v0.6.4` remains published as a previous edition. It pins toolkit 0.20.0 at hub release merge `3c2c872` (tag `toolkit-v0.20.0` approved by the Owner), commit `3c2c87287e5f689f82c27c51f4594712e04e114a`, and standard profile `1.1.0`; the reading site gains the accessibility floor from the hub audit (contrast, 12 px text, 24 px targets, Escape and focus in the phone menu, anchors below the phone bar), an HTML edition that works from disk with search, one "Source" link to the repository with the star count, navbar icons, and read checks in the sidebar. No PDF or Word builder changed; the book-owned Document Control table shows `0.6.4` and a version-history row. The Owner approved this edition on 2026-12-03 (hub `HUB-DEC-055`, `DEC-036`). It was published on 2026-12-03 by run `47139906578` from `6ba45ee` (sample PR 38) with seven assets; the hub catalog lists it (hub PR 215).
- `v0.6.3` remains published as a previous edition. It pins toolkit 0.19.0 at hub release merge `1b13cf3` (tag `toolkit-v0.19.0`), commit `1b13cf321a15efd18ae80182e4185727611d3b33`, and standard profile `1.1.0`; the reading site writes the phone bars and the sidebar into the HTML, so they show without JavaScript and stay still during page transitions, opens each chapter with a one-column header and a section card, shows search results at body size with whole-word highlights, and names the kind of build on the cover. No PDF or Word builder changed; the book-owned Document Control table shows `0.6.3` and a version-history row. The Owner asked for this edition on 2026-12-02 (hub `HUB-DEC-052`). It was published on 2026-12-02 by run `46995364830` from `7b11bdf` (sample PR 37) with seven assets; the hub catalog lists it (hub PR 210).
- `v0.6.2` remains published as a previous edition. It pins toolkit 0.18.0 at hub release merge `76e6cbd` (tag `toolkit-v0.18.0`), commit `76e6cbdefc73d6b521a79d79c3e5836f15bd3a86`, and standard profile `1.1.0`; the reading site gains the circular theme switch, the search palette, the sidebar with read marks and progress, the phone top and Back/Next bars, a content-only page transition and chapter headers. It was published on 2026-12-02 by run `46885666822` from `5e313fb` with seven assets; the hub catalog lists it (hub PR 199, `DEC-034`, Approved).
- `v0.6.1` remains published as a previous edition. It pins toolkit `0.17.0` at hub release merge `8b94672` (tag `toolkit-v0.17.0`), commit `8b946724ebf3b5631f9dfac1cb39bdae80d11e3f`, and standard profile `1.1.0`; the reading site gains whole-word phone tables with the scroll fallback and per-page descriptions, Open Graph/Twitter metadata, a social card, JSON-LD and sitemap `lastmod`. The book-owned Document Control table shows `0.6.1` and a version-history row; publication metadata states `Prepared — not published`. The PDF and Word editions add the `0.6.1` version strings and the new history row; the Markdown edition adds those and changes the `Commit` header to the build commit. No other content changes. It was published on 2026-11-30 by run `46411300862` from `3220ba5` with seven assets; the hub catalog lists it (`DEC-033`, Approved).
- `v0.6.0` remains published as the previous edition. It pins toolkit `0.16.2` at hub release merge `25fb801` (tag `toolkit-v0.16.2`), commit `25fb8010970f95e1d00afbff87f5657d1ce102ba`, with profile `1.1.0`; the Inter edition adds the build-time star link, the 85% print figure scale, whole Word table words and the Document Control `Version` row. It was published on 2026-11-27 with seven assets, tag `v0.6.0` at `145f0cbf77955da89c45c9d1fd599453ae3203bb`; the hub catalog lists it (`DEC-032`, Approved).
- `v0.5.2` remains published as the previous edition. It pins toolkit `0.11.0` at `d4bef53af4c70f86fecdb13d1924c79353dde32f`, with uniform surface table rows and cream rules in every edition, no page transition, compact reading-site scale and rounder controls. The release checked the deployed site's assets. No manuscript content change (`DEC-031`). The Owner inspected the CI-built `book.docx` in desktop Word and approved the tag on 2026-11-15.

- `v0.5.1` remains published as the previous edition. It upgrades to toolkit `0.10.3`: in desktop Word, Contents, the List of Tables and the List of Figures open with their entries and page numbers and can be updated with F9, and captioned tables show alternate-row banding; `v0.4.2` and `v0.5.0` showed those indexes empty until the reader pressed F9. The reading site serves its stylesheets and fonts from a path that current Pages actions publish. No manuscript content change (`DEC-030`).
- `v0.5.0` remains published. It upgrades to toolkit `0.10.1` with the reading-experience redesign, and it is the first published edition with a figure, Figure 1.1 in section 1.3, and a List of Figures (`DEC-028`, `DEC-029`).
- `v0.4.2` remains published. It upgrades to toolkit `0.9.2`, which defines each Word callout style once, makes Contents and the List of Tables native Word fields with visible cached entries, takes table banding from the table style, declares fallback fonts and removes the duplicate rule from the reading site's List of Tables page; no manuscript content change (`DEC-027`). `v0.4.1` and every older published edition remain available (hub `HUB-DEC-031`).
- `v0.2.5` remains published as the previous edition. It upgrades to toolkit `0.6.0`, which adds the Markdown edition `book.md` as a seventh release asset; manuscript content is unchanged apart from the revision history.
- `v0.2.4` remains published as the previous edition. It addresses the independent review findings on the `v0.2.0` front matter and appendices.
- `v0.2.2` was withdrawn on 2026-11-10; its release page and six assets were deleted and its tag stays at `c148518` (`DEC-020`). It had recorded the confirmed author and copyright holder, added third-party notices to the HTML edition and included the portable `mktemp` fix from PR #3.
- `v0.2.3` was withdrawn on 2026-11-10; its release page and assets were deleted and its tag stays at `7b835a5` (`DEC-019`).
- `v0.2.1` is superseded. Its release page and assets were deleted on 2026-11-09 and its tag stays, under hub decision `HUB-DEC-023`.
- Earlier editions `v0.1.0` to `v0.2.0` had their release pages and assets withdrawn; their tags stay (`DEC-016`).
- Reading site: <https://cesarcastrocuba.github.io/handbook-sample-01/>. From 2026-12-10 the handbook is listed on the HandbookForge site's Examples page, not in the library catalog.
- Toolkit `0.27.0` pinned at HandbookForge `v0.27.0` (`DEC-045`; the package, command and module are `handbookforge` since `0.26.0`), commit `edcdb42da2e83fbe219adaa43e76f60d91875c0c`, with profile `1.1.0`, Quarto `1.11.9`, qpdf 11 or later and Inter in the PDF and Word editions.
- `make full` passes for the descriptor, reading order, references and all chapters and appendices.
- `main` is protected: changes arrive through a pull request with passing CI (`DEC-015`), and a branch must be up to date with `main` before merge (hub `HUB-DEC-026`). Since 2026-12-11 the `main` ruleset also requires the CoreForge `hygiene` and `content` jobs, which run in blocking mode (`enforce: true`, CoreForge `CF-DEC-004`; see `CONTRIBUTING.md`).

## Open

- The six-file description is corrected and published in `v0.2.6`; the unified design is published in `v0.2.7`; the independent review is recorded in [`docs/editorial/reviews/v0.2.6-reviews.md`](docs/editorial/reviews/v0.2.6-reviews.md). The independent content review of the `v0.2.0` front-matter and appendix changes and the visual review of the published `v0.2.2` PDF are recorded in [`docs/editorial/reviews/v0.2.4-reviews.md`](docs/editorial/reviews/v0.2.4-reviews.md).

## Next step

None open. `v0.6.8` is published, listed by hub catalog PR 229 and served by the reading site.

## Verification

Run from a clean checkout:

```sh
python3 -m pip install -r requirements.txt
make check
```

`make full` runs descriptor, reading-order, cross-reference and chapter-profile validation for every chapter and appendix and passes. It does not build artifacts. The build and release contract is in [`docs/build/pipeline-spec.md`](docs/build/pipeline-spec.md); the integration source and limits are in [`docs/integration/pinned-toolkit.md`](docs/integration/pinned-toolkit.md).
