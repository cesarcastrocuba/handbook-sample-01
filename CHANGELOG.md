# Changelog

All notable changes to this sample handbook are recorded here. The format follows Keep a Changelog; versions follow semantic versioning once releases begin.

## [Unreleased]

### Changed

- Pins HandbookForge v0.36.0 (`bb6df58`, DesignForge 0.9.1, CoreForge 0.19.0 unchanged); `book.yaml` toolkit `0.36.0`. The web edition's home page opens with the shared full-width hero (title, subtitle, author, edition, licence, Start reading and downloads) and one card per part; chapters, PDF and Word unchanged.
- Pins HandbookForge v0.35.0 (`43e9173`, on CoreForge 0.19.0, whose package ships `coreforge.site.HeadTag` again); `book.yaml` toolkit `0.35.0`. Fresh installs of 0.34.0 could fail at import.
- Pins CoreForge v0.19.0 (`c4ab4f0`: security tests, blocking architecture and coverage checks, `PLAT-DEC-007`) where used; the generated blocks are refreshed.
- CoreForge v0.18.0 and the documentation checks (`PLAT-DEC-008`): the hygiene "Documentation"
  job (report-only for a week), `doc-currency.toml`, generated versions, links and test blocks in
  `CONTRIBUTING.md` and a Documentation line in the pull request template.
- Pins CoreForge v0.17.0 (`5e2e9eb`); no new edition.
- Pins HandbookForge v0.34.0 (`21db683`) and CoreForge v0.16.0; no new edition.
- Pins HandbookForge v0.33.0 (`86db879`) and CoreForge v0.15.0 (`7151176`); the release `verify` job runs `python3 -m coreforge site-check` (HandbookForge 0.32.0 removed its `site_check` forwarder, template 1.25.0).
- Pins HandbookForge v0.31.0 (`f354fc8`) and CoreForge v0.14.0 (`52c4c12`); the CONTRIBUTING stack table is regenerated.
- `make context` writes the book card and chapter summaries into `_build/context/`, and AGENTS.md
  step 9 asks agents to read another book's card and summaries before referencing it (template
  1.22.0).
- HandbookForge 0.30.0 (`971f562`): `make check` gains the `diagrams` step (nothing to check: the
  sample has no Graphviz sources); stack block follows.
- Shared stack: CoreForge 0.13.1 (`8b214ad`, registry with DiagramForge 0.2.0) where pinned; the
  generated stack block in `CONTRIBUTING.md` follows.
- Shared stack: CoreForge 0.13.0 and DesignForge 0.5.0 (no CoreForge commit of its own,
  DesignForge `DF-DEC-004`) where used; the generated stack block in `CONTRIBUTING.md` follows.
- Shared stack (CoreForge `CF-DEC-008`, `CF-DEC-009`): Python 3.14, CoreForge 0.12.1 and the
  forge releases of CoreForge's registry; `CONTRIBUTING.md` carries the generated stack block
  (`coreforge stack-docs --write`) that the hygiene check verifies; Dependabot leaves forge pins
  to the alignment pull requests.
- `hygiene.yml` and `content.yml` pin CoreForge `0.11.0`: the workflow lint job checks the technical stack (CoreForge `CF-DEC-007`).

## [0.7.0] - 2026-12-10

### Changed

- Pin toolkit `0.25.0` from HandbookForge (`16bac1c`; hub `HUB-DEC-066`) under `DEC-043`: the toolkit moved from the hub to HandbookForge.
- The handbook becomes HandbookForge's example: the navbar links to the HandbookForge site instead of the library, the README and setup notes point to HandbookForge, and it leaves the Handbook Hub catalog.
- Manuscript wording: the glossary's Catalog entry names the library index, and Chapter 7's example pins a HandbookForge commit; Document Control gains the `0.7.0` row.

## [0.6.10] - 2026-12-09

### Changed

- Prepare toolkit `0.23.1` at hub release merge `e2c99eb` (hub `HUB-DEC-065`) and edition `0.6.10` under `DEC-042`: the GitHub edition lists its contents as bullets, and the lifecycle figure has a white background like the other figures.

## [0.6.9] - 2026-12-09

### Changed

- Prepare toolkit `0.23.0` at hub release merge `7bbb285` (hub `HUB-DEC-063`), standard profile `1.1.0` and edition `0.6.9` under `DEC-041`. The release workflow also publishes the GitHub edition on the `read` branch: one Markdown file per manuscript file with its figures. The PDF, Word, HTML and Markdown editions are unchanged apart from the version strings.

## [0.6.8] - 2026-12-05

### Changed

- Accessibility: the Document Control subsections (Ownership and Review, Version History, Maintenance and Contributions, License and Usage Notice) are unnumbered, unlisted level-2 headings instead of level 4, so the heading outline skips no level. Toolkit `0.22.1` and standard profile `1.1.0` are unchanged.

## [0.6.7] - 2026-12-04

### Changed

- Prepare toolkit `0.22.1` at hub release merge `e6b83b6` (tag `toolkit-v0.22.1` approved by the Owner), commit `e6b83b6322ad88dfcc1a643716eca992d68c9524`, standard profile `1.1.0` and edition `0.6.7` under `DEC-039`. This version is prepared, not published; current state remains in `PROJECT_STATUS.md`.
- Reading site: a search result that marks a word in a chapter's "Use this chapter when" list keeps the list on its lines instead of collapsing it into overlapping words.

## [0.6.6] - 2026-12-03

### Changed

- Prepare toolkit `0.22.0` at hub release merge `15146e1` (tag `toolkit-v0.22.0` approved by the Owner), commit `15146e18a77bb97f4b2927de0c8cc356c35bb617`, standard profile `1.1.0` and edition `0.6.6` under `DEC-038`. This version is prepared, not published; current state remains in `PROJECT_STATUS.md`.
- Reading site: the cover's Start reading opens the Introduction; on a phone, the chapter sections stay reachable as numbered dots under the top bar; a section link never leaves the section invisible.
- The PDF, Word and Markdown editions change only in the `0.6.6` version strings and the new version-history row (and the Markdown `Commit` header); no PDF or Word builder changed in toolkit `0.22.0`.

## [0.6.5] - 2026-12-03

### Changed

- Prepare toolkit `0.21.0` at hub release merge `745a099` (tag `toolkit-v0.21.0` approved by the Owner), commit `745a09992be9c187b6b6a5e5e26c0b097a1d395e`, standard profile `1.1.0` and edition `0.6.5` under `DEC-037`. This version is prepared, not published; current state remains in `PROJECT_STATUS.md`.
- Reading site: a search highlight no longer splits the word it marks, and search excerpts start and end on whole words; phone tables keep their rounded edge without a band under the last row; pages end with less empty space before the footer; the cover opens the first sidebar section (front matter).
- The PDF, Word and Markdown editions change only in the `0.6.5` version strings and the new version-history row (and the Markdown `Commit` header); no PDF or Word builder changed in toolkit `0.21.0`.

## [0.6.4] - 2026-12-03

### Changed

- Prepare toolkit `0.20.0` at hub release merge `3c2c872` (tag `toolkit-v0.20.0` approved by the Owner), commit `3c2c87287e5f689f82c27c51f4594712e04e114a`, standard profile `1.1.0` and edition `0.6.4` under `DEC-036`. This version is prepared, not published; current state remains in `PROJECT_STATUS.md`.
- Reading site: the accessibility floor from the hub audit (contrast, 12 px text, 24 px targets, Escape and focus in the phone menu, anchors below the phone bar, long URLs that wrap); an HTML edition that works from disk, with search; one "Source" link to the repository with the GitHub icon and the star count, instead of a separate star link; icons on the desktop navbar links; read checks in the sidebar.
- The PDF, Word and Markdown editions change only in the `0.6.4` version strings and the new version-history row (and the Markdown `Commit` header); no PDF or Word builder changed in toolkit `0.20.0`.

## [0.6.3] - 2026-12-02

### Changed

- Prepare toolkit `0.19.0` at hub release merge `1b13cf3` (tag `toolkit-v0.19.0` approved by the Owner), commit `1b13cf321a15efd18ae80182e4185727611d3b33`, standard profile `1.1.0` and edition `0.6.3` under `DEC-035`. This version is prepared, not published; current state remains in `PROJECT_STATUS.md`.
- Reading site: the phone bars and the sidebar are written into the HTML at build time, so they show without JavaScript and stay in place during page-to-page transitions; each chapter and appendix opens with a one-column header and a card with its sections and summary; search results use body-sized titles and highlight whole words; the cover names the kind of build.
- The PDF, Word and Markdown editions change only in the `0.6.3` version strings and the new version-history row (and the Markdown `Commit` header); no PDF or Word builder changed in toolkit `0.19.0`.

## [0.6.2] - 2026-12-02

### Changed

- Prepare toolkit `0.18.0` at hub release merge `76e6cbd` (tag `toolkit-v0.18.0` approved by the Owner), commit `76e6cbdefc73d6b521a79d79c3e5836f15bd3a86`, standard profile `1.1.0` and edition `0.6.2` under `DEC-034`. This version is prepared, not published; current state remains in `PROJECT_STATUS.md`.
- Reading site: the theme switch reveals the new theme in a circle from the toggle; search opens as a palette (`Ctrl`/`Cmd`+`K` or `/`) with grouped, highlighted results; the sidebar shows the book's parts with counts, chapter numbers, the current page, read marks and a progress line kept in the reader's browser; on phones a slim top bar and a fixed Back/Next bar stay in reach; only the text area fades and slides between pages; every chapter and appendix opens with a header showing its position, reading time, sections and a section track.
- The PDF, Word and Markdown editions change only in the `0.6.2` version strings and the new version-history row (and the Markdown `Commit` header); no print or Markdown builder changed in toolkit `0.18.0`.

## [0.6.1] - 2026-11-30

### Changed

- Prepare toolkit `0.17.0` at hub release merge `8b94672` (tag `toolkit-v0.17.0` approved by the Owner), commit `8b946724ebf3b5631f9dfac1cb39bdae80d11e3f`, standard profile `1.1.0` and corrective edition `0.6.1` under `DEC-033`. Published 2026-11-30 by run `46411300862` from `3220ba5` with seven assets; the hub catalog lists it. Current state remains in `PROJECT_STATUS.md`.
- Reading site: tables on phones keep words and headers whole, fit where they can, and keep the scroll fallback with an edge shadow and keyboard access. Every page gets a distinct description, Open Graph and Twitter metadata, the 1200 × 630 book card, Schema.org `Book`/`Chapter`/`WebPage`/`BreadcrumbList` JSON-LD and a sitemap `lastmod` from each source commit.
- The PDF and Word editions add the `0.6.1` version strings and the new version-history row; the Markdown edition adds those and changes the `Commit` header to the build commit. No other content changes.

## [0.6.0] - 2026-11-27

### Changed

- Prepare toolkit `0.16.2` at hub release merge `25fb801` (tag `toolkit-v0.16.2`), commit `25fb8010970f95e1d00afbff87f5657d1ce102ba`, standard profile `1.1.0` and edition `0.6.0` under `DEC-032`. Published 2026-11-27 with seven assets, tag `v0.6.0` at `145f0cbf77955da89c45c9d1fd599453ae3203bb`; the hub catalog lists it. Current state remains in `PROJECT_STATUS.md`.
- Every edition uses Inter for text and headings; the PDF body is 9.5 pt and the Word edition embeds Inter and JetBrains Mono. Source Sans 3 and Source Serif 4 are no longer used.
- Figures print at 85% of their stated size and a figure that nearly fits the gap in front of it is scaled further, never below 75% of its natural size, in the PDF and Word editions (change `0081`). Callout boxes stay whole, and in Word no paragraph before a box or inside it keeps with next.
- The reading site's navbar shows the repository's GitHub star count, read at build time by the release workflow; without a count the link is shown alone.
- qpdf 11 or later compacts the release PDF losslessly. The workflows adopt the template's `ci.yml` and `release.yml`, including the deployed-site check and the optional book-owned extra release assets.
- No word is split inside a table cell in Word: table columns floor on Inter word widths (toolkit `0.16.2`).
- Front matter tables now number from `0` (the Introduction's reading-routes table is `Table 0.1`), appendices use their letter and unnumbered back matter uses `BM.N` (change `0051`). The List of Tables reflects the new labels; no manuscript prose changes.
- The book-owned Document Control table gains the required `Version` row for `0.6.0` (change `0064`); the 0.14.0 build rule validates it.

## [0.5.2] - 2026-11-15

### Changed

- Prepare toolkit `0.11.0`, pinned at hub `d4bef53af4c70f86fecdb13d1924c79353dde32f`, under Owner decision `DEC-031` / hub `HUB-DEC-042`.
- Tables use uniform surface-filled body rows without alternate stripes and light cream `#DDD3C0` rules in HTML, PDF and DOCX.
- The reading site uses smaller typography and rounder controls, with no page transition; guarded reading progress, reveals and hover/focus feedback remain.
- The release workflow verifies deployed reading-site assets after Pages deployment. Pull-request CI builds a preview with `book.docx` for the Owner's Word check before tagging.
- No manuscript content change. This version is prepared, not published; current state remains in `PROJECT_STATUS.md`.

## [0.5.1] - 2026-11-14

### Changed

- Word edition: Contents, the List of Tables and the List of Figures show their entries with page numbers as soon as the file is opened, with no prompt; they are still Word fields, so F9 updates them. Captioned tables show alternate-row banding in Word again.
- Reading site: stylesheets and fonts are served from `handbook-render/` instead of a hidden directory, so current Pages actions publish them correctly.
- Built with hub toolkit `0.10.3` at commit `58384af`; the release workflow installs LibreOffice and builds with `--require-page-numbers`.
- In desktop Word, updating the field (F9) still works, and "Update entire table" also works for the List of Tables and the List of Figures.
- No manuscript content change.

## [0.5.0] - 2026-11-14

### Added

- Figure 1.1, an original lifecycle diagram in section 1.3, so the figure path is exercised in every edition: a figures page on the reading site, a List of Figures in PDF and Word, and the caption in the Markdown edition.

### Changed

- Reading site: a cover page with the edition and a "Start reading" link; the sidebar groups the book into parts; every page carries an edition footer; list pages (tables, figures) are ordinary pages with search and navigation; favicon and social metadata; subtle motion that is disabled when the reader prefers reduced motion. The book theme is generated from the design tokens.
- Word and PDF: a List of Figures when the book has figures.
- Built with hub toolkit `0.10.1` at commit `d4480f9`; the dark web theme moves to `cosmo`, as the toolkit upgrade note requires.

## [0.4.2] - 2026-11-14

### Changed

- Word callout titles are bold and coloured, because each callout style is now defined once.
- Contents and the List of Tables are real Word fields that update, and they show their entries in viewers that do not update fields.
- Table banding comes from the table style, and the document declares fallback fonts.
- The List of Tables page on the reading site shows one rule under its title instead of two.
- Built with hub toolkit `0.9.2` at commit `2e29438`, which fixes the Word style definitions, replaces the static List of Tables with native contents and caption fields, and removes the duplicate title rule.
- No manuscript content change.

## [0.4.1] - 2026-11-13

### Changed

- Section 2.2 closing callouts now use the warning and important roles, matching the rest of the book.
- Every Review Checklist callout carries the neutral review role, rendered grey in HTML, PDF and DOCX.
- The List of Tables link moved from the top navigation to the book sidebar below Document Control.
- Built with hub toolkit `0.9.1` at commit `298d703`, which aligns the hub and book width and rebuilds the Word callouts, table alignment and licence blocks.

## [0.4.0] - 2026-11-13

Published 2026-11-13 by run `43428501092` from commit `12f8d46`. Built with hub toolkit `0.9.0` at commit `e6c18d0`.

### Changed

- The hub and book web chrome now share the compact scale, 1040 px navigation, Pages library link and a dedicated List of Tables page.
- Callouts use one palette across HTML, PDF and DOCX; PDF callouts never split and Word boxes keep together.
- PDF and Word use the cream canvas and alternating table rows; Word captions are centered and the outer table border is gone. Word has a static List of Tables.
- No manuscript content change.

## [0.3.0] - 2026-11-13

Published 2026-11-13 by run `43342066827` from commit `3322411`. Built with hub toolkit `0.8.0` at commit `9921dbe`.

### Changed

- Editorial type system upgraded to Source Sans 3 for text and Source Serif 4 for headings across
  HTML, PDF and DOCX.
- Reading site gains the generated book chrome and a List of Tables; PDF captions and table
  numbering are chapter-based and the List of Tables is present.
- DOCX gains Contents, page breaks, teal table headers, callout styles and a List of Tables field.
- No manuscript content change.

## [0.2.7] - 2026-11-12

Published 2026-11-12 by run `43290998984` from commit `49f2209`. Built with hub toolkit `0.7.0` at commit `e34ec02` (tag `toolkit-v0.7.0`).

### Changed

- Reading site and downloads upgraded to the unified design: Liberation Sans as the brand typeface,
  self-hosted WOFF2 with OFL notices, a generated light/dark theme, full-book search, a report-an-issue
  action, and source and downloads links in the navigation.
- PDF and DOCX editions use the same token palette; the DOCX names Arial as the metric-compatible
  family and JetBrains Mono for code.
- No manuscript content change: the edition carries the same Introduction, Chapters 1-8, Appendices
  A-C and References as `v0.2.6`.

## [0.2.6] - 2026-11-11

Published 2026-11-11 by run `43063144576` from commit `1d73db9`. Built with hub toolkit `0.6.0` at commit `c200fd2`.

### Fixed

- Corrected the description of a release to seven files, including the Markdown edition, in Chapter 7, Appendix B and Appendix C.

## [0.2.5] - 2026-11-11

Published 2026-11-11 by run `42989074637` from commit `c8c8703`. Built with hub toolkit `0.6.0` at commit `c200fd2`.

### Changed

- Built with toolkit 0.6.0; adds the Markdown edition (`book.md`) to the release. No manuscript content change other than the revision history.

## [0.2.4] - 2026-11-10

Published 2026-11-10 by run `42810374270` from commit `cd99d7a`. Built with hub toolkit `0.5.0` at commit `4e006be`.

### Added

- Added reusable gate checklists for Brief, Outline, Pilot, and Release gates to Appendix B (B.1).
- Added an Approval record block to both the brief and outline templates in Appendix A (A.1).
- Added glossary definitions for "Release" and "Verified artifact set" to Appendix C (C.1).

### Changed

- Updated Appendix C.2 worked example to use the refined definitions of release and verified artifact set.
- Clarified product-name convention in Introduction to distinguish checkable toolchain prerequisites and citations from illustrative examples.

### Fixed

- Clarified Appendix B.1 example to base changes-requested verdict on insufficient claim support rather than secondary-source tier alone.
- Removed premature claims in Chapter 7 that the book has not been released or deployed, resolving conflict with Document Control version history.

### Verified

- Recorded independent reviews in [`docs/editorial/reviews/v0.2.4-reviews.md`](docs/editorial/reviews/v0.2.4-reviews.md): the content review of v0.2.0 front matter and appendices (verdict CHANGES_REQUESTED, resolved in PR #8) and the visual review of the published v0.2.2 PDF (all 55 pages compared with HTML edition; verdict APPROVE with no defects and section numbers visible).

## [0.2.3] - 2026-11-10

Withdrawn 2026-11-10. Built by mistake from `7b835a5` before the corrections merged; it carried the v0.2.2 manuscript under the 0.2.3 label. The release page and assets were deleted and the tag stays (`DEC-019`).

## [0.2.2] - 2026-11-09

Withdrawn 2026-11-10 (`DEC-020`). The release page and assets are deleted and the tag stays.

Published 2026-11-09 by run `42621799383` from commit `c148518`. Built with hub toolkit `0.5.0` at commit `4e006be`.

### Changed

- Named Franz César Castro Cuba as author and copyright holder, replacing the placeholder attribution.
- Added a Third-Party Notices page to the HTML edition, listing the Quarto `site_libs` libraries with their versions, copyright lines and licenses, and reproducing the full MIT and Apache-2.0 texts.
- `v0.2.1` is superseded; its release page and assets were deleted on 2026-11-09 and its tag stays (`HUB-DEC-023`).

### Fixed

- Made the `full` target's temporary profile file portable across GNU and BSD/macOS `mktemp`, removed the rename race and cleaned up the temporary directory on exit and termination (PR #3).

## [0.2.1] - 2026-11-08

Built with hub toolkit `0.5.0` at commit `4e006be`.

### Changed

- JetBrains Mono replaces Cascadia Code, Liberation Sans is supplied by the toolkit and the DOCX template is regenerated.
- Brought the status, decision log, notice and descriptor in line with the published releases.

### Removed

- Withdrew the release pages and assets of `v0.1.0` to `v0.2.0`. Their tags remain.

## [0.2.0] - 2026-11-07

Built from `afa3d21` with hub toolkit commit `5f96202`.

### Changed

- Replaced the Preface and Reading Paths with an Introduction chapter and reworked Document Control.
- Numbered appendix subsections consecutively after the first section.
- Print layout updated through the toolkit pin; removed a link that left the book.

## [0.1.2] - 2026-11-07

Built from `ea8d6a5` with hub toolkit commit `62e37ab`.

### Changed

- Bundled Selawik and Cascadia Code fonts and black headings, through the toolkit pin.

## [0.1.1] - 2026-11-07

Built from `f0a508e` with hub toolkit commit `988773c`.

### Fixed

- Heading and table-of-contents rendering, through the toolkit pin and the Typst table-of-contents depth.

## [0.1.0] - 2026-11-06

First published edition, built from `2009966` with hub toolkit commit `7820172`. The entries below record the work before it.

### Added

- Bootstrap scaffold for the sample handbook *Handbook Authoring and Publishing*.
- Agent-neutral roles, editorial gates and contribution workflow.
- Proposed editorial brief, outline and content profile.
- Lightweight SDD proposal for the bootstrap.
- Dependency-free repository consistency check.

### Changed

- Replaced the separate Preface and Reading Paths with a single Introduction chapter covering purpose, objectives, scope, audience, structure, task-based routes and conventions.
- Reworked Document Control to keep only human-maintained ownership, version history, maintenance and licensing; generated edition fields are supplied by the toolkit at build time.
- Numbered appendix subsections consecutively after the first section (`A.2`–`A.3`, `B.2`–`B.3`, `C.2`–`C.3`) to match chapter numbering, without touching headings inside template code blocks.

### Fixed

- Removed the Gate 3 deadlock: Gates 1 and 2 now authorize the pilot file while Gate 3 is pending; Gate 3 approves the reviewed pilot and authorizes expansion.
- The check enforces only the pilot file boundary and gate ordering; section 2.2 scope and owner authorization remain review responsibilities.
- Corrected documentation and check output that overstated file-level enforcement as section-level or proof of owner authorization.
- Gate state is machine-readable in `docs/editorial/gates.json`, explained in `docs/editorial/gates.md`, and enforced by state-machine tests.
- Pinned public-hub toolkit integration via direct Git requirement at full SHA `0e8d897acae67d55eb09bf06a6e890d07d187779` with `#subdirectory=tools`.
- Draft `book.yaml` and empty `manuscript/book.yml`; profile reference is `standard` `0.2.0`, contingent on hub branch approval.
- CI installs the pinned toolkit and runs the fast `validate-book` check; `make full` fails explicitly until pilot, content validation and artifacts exist.
