← [Appendix B — Gate and Review Checklists](appendix-b-gate-review-checklists.md) · [Contents](../../README.md) · [References](../back-matter/references.md) →

# Appendix C — Glossary

The glossary fixes the vocabulary used across the book. It is deliberately selective: a term appears only when readers or reviewers need a shared meaning to make a decision, not because the term exists somewhere in the manuscript.

> [!NOTE]
>
> ### When to Use This Chapter
>
> - Two sections use the same term with different meanings.
> - A reviewer needs the book’s definition rather than a general dictionary definition.
> - A new contributor needs the minimum vocabulary for a review.
> - A maintenance edit risks changing a term without changing its dependent sections.

> [!TIP]
>
> ### Key Takeaway
>
> Define a term where it first matters, then keep the glossary consistent with the chapter usage. A glossary that drifts from the prose is worse than no glossary because it creates a second, conflicting source of truth.

## C.1 Glossary Terms

**Definition.** A glossary is a curated list of terms whose meaning is fixed for this book, together with a short definition and, where useful, the section that develops it. It is not an automatic index and it is not a dictionary of every technical word.

**Purpose.** The glossary reduces ambiguity during review. A reader can check what “pilot”, “profile” or “release” means here instead of importing a meaning from a different team. A reviewer can point to the shared definition when a section uses a term loosely.

**What it includes.** Each entry names the term and gives a one- or two-sentence definition in the book’s context. Add a cross-reference only when the reader needs the full argument. The entries below cover the editorial and publication vocabulary used in this book.

- **Brief.** The approved record of the reader, promise, scope, non-goals, evidence, owner and change rule.
- **Build once.** Producing the release artifacts one time from an approved commit and publishing those exact bytes.
- **Catalog.** The library index of approved releases; it links to immutable assets and does not mirror manuscript content.
- **Checksum.** A hash of an artifact used to detect a change in its bytes; equality is not editorial approval.
- **Content profile.** A declared set of required chapter and section elements, version 1.0.0 in this book.
- **Cross-reference.** An explicit pointer to a labelled section, figure, table or other element.
- **Exception.** An owner-approved, recorded deviation from a profile element.
- **Gate.** An owner decision that authorizes the next phase, such as brief, outline, pilot, expansion or release.
- **Manifest.** The publication identity document recording the book, commit, tool versions, command and artifact hashes.
- **Non-goal.** An attractive adjacent subject that the handbook deliberately excludes.
- **Pilot.** One written section used to test the brief, profile and review process before expansion.
- **Reading order.** The declared list of canonical manuscript files grouped by front matter, chapters, back matter, appendices and references.
- **Release.** An owner-authorized publication of a verified artifact set from a specified source commit. A catalog update makes that release discoverable; it is not the release itself.
- **Review record.** Durable evidence of the reviewed commit, commands, findings and verdict.
- **Source bundle.** The archive of canonical sources and build inputs at the release commit.
- **Source ledger.** A record of claims, confidence, evidence and review triggers used during research.
- **Staging directory.** A private build directory where artifacts are produced and verified before atomic exposure.
- **Verified artifact set.** The seven-file build output — the HTML ZIP, PDF, DOCX, single-file Markdown edition, source ZIP, publication manifest and checksums — whose identity, membership, hashes and formats have passed verification. Passing these checks does not authorize publication.

**Why it is needed.** Terms migrate. “Review” can mean a quick read, a formal verdict or a quality assurance phase. “Release” can mean a tag, a PDF upload or a catalog update. Without a fixed vocabulary, a review can appear to agree while discussing different things. The glossary makes the disagreement visible.

**Example.** *Illustrative only: a review comment.* A reviewer writes “the release is not ready”. The author reads this as “the PDF needs another edit”; the reviewer means “the catalog still points to a branch”. The glossary’s definitions of release, manifest and catalog expose the mismatch, and the review can proceed with a concrete finding.

> [!WARNING]
>
> ### Common Pitfall
>
> A glossary that is written once and never checked becomes a second source of truth. When a chapter redefines a term, update the glossary in the same change or remove the term.

> [!IMPORTANT]
>
> ### Decision & Trade-off
>
> A glossary can be selective or exhaustive.
>
> | Scope | Choose when | Consequences |
> |:---|:---|:---|
> | Selective decision vocabulary | The book uses a small shared set of terms | Easy to maintain and review; some readers may need an external dictionary. |
> | Exhaustive terminology list | The book is a reference and terms repeat across many sections | Broad coverage; high drift risk and a large maintenance surface. |
> | Automatic glossary links | A generated index is the primary navigation model | Broad reach; noisy prose and stale anchors unless the source is curated. |
>
> Keep the glossary selective. Add a term only when its definition changes a decision or has already caused a review disagreement.

## C.2 Worked Example — Resolving a Term Conflict

*In practice:* two chapters use “release” differently. The editor resolves the conflict before the next review.

1.  Find the first use of the term and read its surrounding decision.
2.  Compare the chapter definition with the glossary entry.
3.  Decide which meaning serves the reader promise.
4.  Update the chapter or the glossary, not both in different directions.
5.  Check references to the term in other chapters.
6.  Record the change in the review and changelog.
7.  Add a cross-reference only if the reader needs the fuller argument.

In the illustrative case, one chapter uses “release” for a published artifact set and another uses it for a catalog update. The editor defines release as the owner-authorized publication of the verified artifact set and treats the catalog update as a separate discovery step. The glossary and both chapters now agree.

> [!NOTE]
>
> ### Review Checklist
>
> - Is every glossary term used in the book with the same meaning?
> - Does each entry define the term in this book’s context?
> - Are cross-references explicit and resolvable?
> - Is the glossary free of automatic, indiscriminate links?
> - Did a wording change update both the chapter and the glossary?
> - Is the term list small enough to review and maintain?

## C.3 Further Reading

- Diátaxis, *A systematic framework for technical documentation authoring*: <https://diataxis.fr/> — distinguishes reference material from explanation and how-to guidance.
- ISO/IEC/IEEE 29148:2018: <https://www.iso.org/standard/72089.html> — terminology and requirements quality.
- CommonMark, *CommonMark Spec*: <https://spec.commonmark.org/> — the Markdown syntax used by the glossary and manuscript.

---

← [Appendix B — Gate and Review Checklists](appendix-b-gate-review-checklists.md) · [Contents](../../README.md) · [References](../back-matter/references.md) →
