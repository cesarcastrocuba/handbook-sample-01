# Change 0013 — Edition 0.6.8: heading levels

Branch `content/accessibility-0.6.8` from `main` `419910e`. Decision: `DEC-040`.

## Change

- `manuscript/front-matter/title.qmd`: the four Document Control subsections are
  `## … {.unnumbered .unlisted}` instead of `####`; Version `0.6.8` and its revision row.
- `publishing/metadata.yaml` version `0.6.8`; `CHANGELOG.md`, `DECISIONS.md` (`DEC-040`) and
  `PROJECT_STATUS.md`.
- Toolkit `0.22.1` and profile `1.1.0` are unchanged. The only figure, Figure 1.1, already has a
  `fig-alt`.

## Word impact

The four headings take the Heading 2 style, and the Word Contents field (`TOC \o "1-3"`) lists them
under Document Control. The Owner checks the DOCX in desktop Word before the tag.

## Verification

`make check` locally; a local preview build gives the DOCX for the Owner's check.
