← [1. Why Handbooks Fail](ch01-why-handbooks-fail.md) · [Contents](../../README.md) · [3. Profiles and Exceptions](ch03-profiles-and-exceptions.md) →

<a id="sec-editorial-contract"></a>

# 2. The Editorial Contract

A handbook without an editorial contract is governed by whoever is most persuasive in the review meeting. The contract makes the reader, the promise, the boundary and the evidence explicit before drafting begins, so later work can be accepted or rejected against a shared record rather than against taste.

> [!NOTE]
>
> ### When to Use This Chapter
>
> - A team has a handbook idea but no agreed reader or outcome.
> - A draft keeps expanding because every adjacent subject seems useful.
> - A reviewer needs a defensible basis for rejecting out-of-scope work.
> - An owner needs to delegate editorial decisions without rereading every draft.

> [!TIP]
>
> ### Key Takeaway
>
> A brief is useful only when it changes a decision: it names the reader, the promise, the exclusions, the evidence and the owner. If it cannot reject work, it is a description rather than a contract.

## 2.1 Reader, Promise and Non-Goals

**Definition.** The reader is the person or role the handbook is written for, together with the situation in which they will use it. The promise is the outcome the handbook commits to help that reader reach. The non-goals are the attractive adjacent subjects the handbook deliberately does not cover.

**Purpose.** These three decisions prevent the two most common editorial failures: writing for an imaginary general audience and treating every related subject as mandatory. A named reader gives the author a test for relevance. A promise gives the reader a reason to choose this handbook over a search result. Non-goals protect the promise when the draft is under pressure to grow.

**What it includes.** A useful reader statement names a role, a context and a level of prior knowledge. “Backend engineers integrating the payments API in a sandbox” is testable; “developers” is not. A promise names an observable outcome and, where possible, the evidence that the reader reached it. Non-goals name subjects that a reasonable reader might expect but that the handbook will not cover, together with a pointer to where those subjects belong.

**Why it is needed.** Without a reader, the author writes for the review committee, the imagined beginner and the expert simultaneously. The result is either patronising or incomplete, and every reviewer can defend a different addition. Without a promise, the handbook is judged by volume. Without non-goals, a section on pricing is followed by refunds, then support escalation, then a history of the billing platform. Each addition is locally reasonable; together they make the book unmaintainable.

**Example.** *Illustrative only: the Northwind CLI Handbook.* The reader is a platform engineer who has installed the CLI but has not yet automated a deployment. The promise is a working deployment to a non-production environment with a recorded rollback command. Non-goals are the CLI’s internal implementation, cloud pricing and the organisation’s change-approval policy. Those subjects link to the architecture notes, the finance guide and the change-management process instead.

> [!WARNING]
>
> ### Common Pitfall
>
> A promise expressed as a list of topics cannot tell the reader what success looks like. The symptom is a review that debates completeness instead of outcomes. Rewrite the promise as an observable result, then list the minimum topics needed to reach it.

> [!IMPORTANT]
>
> ### Decision & Trade-off
>
> A narrow promise is easier to finish and easier to trust; a broad promise attracts more readers and costs more to maintain.
>
> | Choice | Choose when | Consequences |
> |:---|:---|:---|
> | Narrow, outcome-led promise | The reader has a specific recurring decision | Clear completion test; some adjacent readers must use another artifact. |
> | Broad introductory promise | The book is the only entry point and the owner can maintain it | Wider reach; higher risk of shallow sections and scope drift. |
> | Promise defined by the current backlog | The material already exists and the reader is known | Fast start; the backlog may encode accidents rather than reader needs. |
>
> Start narrow. Broaden only when evidence shows that the same reader needs the additional outcome and the owner accepts the maintenance cost.

## 2.2 The Brief as a Decision Record

A brief is often mistaken for a summary of what the author intends to write. That version is easy to produce and almost useless: it gives a reviewer nothing to reject. A useful editorial brief is a decision record. It names the reader, the promise, the boundary, the evidence of quality and the person who may change them. Writing can then be judged against the record instead of against taste.

**Definition.** An editorial brief is a short, approved record of the decisions that constrain a handbook: who it serves, what it promises, what it excludes, how quality will be evidenced, who owns those decisions and when they will be reviewed. It is not a table of contents, a marketing summary or a delivery schedule.

**Purpose.** The brief lets an author decide what to research, a reviewer decide what is out of scope and an owner delegate judgment without rereading every draft. It converts a vague intention — “write a handbook about the API” — into a set of commitments that can be checked. The brief is also the place to record uncertainty, so an assumption is visible before it becomes a claim.

**What it includes.** A useful brief records the reader and the situation in which that reader will use the book; the outcome the book promises; the subjects inside the boundary; the subjects deliberately outside it; the evidence that will make a claim acceptable; the owner of each decision; and the rule for changing the brief. It also records assumptions that could invalidate the work, such as a public sandbox, an unstable draft standard or a dependency on another team’s release schedule.

The boundary is the part authors resist most. A list of included topics feels generous; a list of non-goals feels restrictive. The restriction is the point. Without non-goals, every adjacent subject can be defended as useful, and the handbook grows until it has no reader. The brief should be short enough to read in one sitting and specific enough that two reviewers reach the same decision about a proposed section.

**Why it is needed.** Handbooks fail quietly when the brief is missing. Authors write the subjects they know, reviewers ask for the subjects they expected, and the final document is a negotiation rather than a contract. Scope grows by accretion: a section on pricing is added because a reader might ask, then a section on refunds because pricing is incomplete, then a support escalation guide because refunds are incomplete. Each addition is locally reasonable. Together they destroy the promise.

A decision record changes the review question. The reviewer no longer asks “is this interesting?” but “does this serve the declared reader and promise?” A paragraph that is accurate, well written and out of scope is still out of scope. That judgment is possible only when the brief states the boundary before the draft exists.

The same discipline applies to ownership and change. A brief without an owner becomes a shared suggestion; when two teams disagree, the draft grows to include both interpretations. Recording the owner, the review route and the change trigger gives disagreement a place to end. It also makes the brief revisable: when the reader or product changes, the record is updated deliberately instead of being quietly contradicted by the next section.

Evidence is a decision too. “High quality” is not a test; “every request reproduced against the public sandbox on the release commit” is. Choose the evidence method before drafting, because a method chosen afterwards tends to justify what was already written.

**Brief quality check.** Before approving a brief, confirm that:

- □ The primary reader is a role or situation, not “everyone”.
- □ The promise names an outcome the reader can recognize, not a topic.
- □ The non-goals exclude at least one attractive adjacent subject.
- □ Every quality claim has an evidence method.
- □ One person owns scope decisions and one person can review them independently.
- □ The change rule says when the brief is revisited and what triggers a new edition.

**Example.** *Illustrative only: the Atlas Payments API Handbook.* The brief below is fictional, but every row is a decision that could reject a draft.

<a id="tbl-illustrative-brief"></a>



Table 2.1: Illustrative brief for a fictional API handbook; names, targets and evidence are not real.

| Brief field | Decision recorded for the illustrative handbook |
|:---|:---|
| Reader | Backend engineers at partner companies integrating the Atlas Payments API; not finance staff or end customers. |
| Promise | From a sandbox key to one idempotent payment and one verified webhook within a working day. |
| In scope | Authentication, idempotency, webhook verification, error recovery and rate limits. |
| Out of scope | Pricing, refund policy, hosted checkout UI and production support escalation. |
| Evidence | Every request and response reproduced against the public sandbox; support tickets sampled; latency figures labeled illustrative. |
| Ownership | API platform lead owns scope; security reviews authentication; a support engineer reviews recovery paths. |
| Change rule | Re-reviewed at each API minor release; a breaking change starts a new edition. |
| Assumptions | The sandbox remains public; partner authentication uses OAuth client credentials. |



The table is intentionally short. Each row can reject work: a draft about pricing is out; a promise that cannot be demonstrated in a day is revised; an unverified latency claim is removed. That is the test of a decision record. A brief that cannot reject a paragraph is only a wish list with headings.

Read the example as a set of refusals, not a description. It refuses a pricing chapter, a customer-facing tone, an unsupported latency claim and an unowned change. Those refusals are what make the eventual document coherent. A useful counterfactual is to delete the brief and ask which decisions would be renegotiated; if only the title changes, the brief is decoration. If the reader, boundary, evidence, owner or review trigger changes, those are the decisions the record must keep.

> [!WARNING]
>
> ### Common Pitfall
>
> A topic list masquerading as a brief: “Document authentication, errors, webhooks and rate limits.” It names subjects but not the reader, the promise, the boundary or the evidence. The consequence is predictable: reviewers ask for everything, the author adds sections to satisfy them, and no one can say when the work is complete. The correction is to rewrite each topic as a decision — who needs it, what outcome it enables, what evidence will make it acceptable — and to move the attractive adjacent subjects into non-goals. Name an owner for the boundary before drafting begins.

> [!IMPORTANT]
>
> ### Decision & Trade-off
>
> The brief should be the shortest record that still lets a reviewer reject out-of-scope work. The trade-off is between speed and traceability.
>
> | Option | Choose when | Consequences |
> |:---|:---|:---|
> | One-page decision brief | One owner, a stable reader and reversible scope | Fast approval and a clear boundary; regulated or multi-team work may need a separate evidence plan. |
> | Detailed content specification | Several teams, contractual or regulatory review, or many dependencies | Strong traceability and acceptance criteria; slower to approve and easy to freeze structure too early. |
> | Backlog only | Exploratory notes or a short-lived internal page | Low upfront cost; high scope drift and no defensible basis for review. |
>
> For a maintained handbook, the one-page decision brief is the default. Escalate to a content specification only when the cost of a wrong boundary is higher than the cost of a slower approval.

## 2.3 Scope Boundaries, Ownership and Change Control

**Definition.** A scope boundary is the explicit line between subjects the handbook owns and subjects it merely references. Ownership is the named person who can accept, reject, retire or delegate changes. Change control is the rule that says when the boundary, the reader or the evidence must be revisited.

**Purpose.** Boundaries and ownership turn the brief from a statement of intent into an operating contract. They answer the questions that otherwise return in every review: who decides, what happens when a reader asks for one more subject, and how a correction enters the book without reopening the whole scope.

**What it includes.** Record the in-scope outcome, the exclusions, the owner, the reviewers and their decision rights, the location of the source of truth, the change trigger and the route for an approved exception. A change trigger can be a product release, a standards revision, a support trend or a calendar review. An exception route states who may approve a temporary deviation and where the approval is recorded.

**Why it is needed.** Shared ownership becomes no ownership when a decision is contested. A committee can review quality but cannot substitute for a person who must say yes or no. Without a change rule, a handbook silently becomes stale after a product change, and readers cannot tell whether the omission is deliberate. The boundary and the change rule are as much a part of the contract as the prose.

**Example.** *Illustrative only: a data-platform onboarding handbook.* The platform lead owns the reader promise and the scope boundary. A security reviewer owns the authentication section. A support engineer reviews recovery paths. The change trigger is a platform minor release; a breaking release starts a new edition. A temporary exception for a beta feature must be approved by the platform lead and recorded in the handbook’s change log.

> [!WARNING]
>
> ### Common Pitfall
>
> “The team owns it” is usually a way to avoid naming a decision-maker. When two interpretations conflict, the draft grows to contain both. Name one accountable owner, give reviewers a defined scope and record the decision route.

> [!IMPORTANT]
>
> ### Decision & Trade-off
>
> Ownership can be concentrated or distributed. Both can work if the decision rights are explicit.
>
> | Model | Choose when | Consequences |
> |:---|:---|:---|
> | Single accountable owner | One reader promise and a stable boundary | Fast decisions; a key-person dependency if the owner leaves. |
> | Owner plus specialist reviewers | Authentication, security or operations require domain review | Stronger evidence; review latency and possible conflicting advice. |
> | Editorial committee | The handbook is a shared institutional asset | Broad representation; slow decisions and a tendency to avoid removal. |
>
> Use one accountable owner with named specialist reviewers. A committee can advise, but it should not be the final owner of scope.

## 2.4 Worked Example — Turning a Brief into a Boundary

*In practice:* an editor receives a request to “document the reporting API”. The request names no reader and no outcome. The editor runs a short contract workshop before writing.

1.  Ask who will use the result and what decision they need to make. The answer identifies analysts preparing a scheduled export, not application developers.
2.  Write the promise as an observable outcome: produce a scheduled CSV export and verify its row count.
3.  List the attractive adjacent subjects: dashboard design, data modelling and warehouse administration. Move them to non-goals with links to their owners.
4.  Name the API product owner as accountable and a support analyst as reviewer of failure paths.
5.  Set the change trigger: a new export endpoint or a change to the authentication model.
6.  Record one approved exception: a beta endpoint may be documented behind a beta banner until the endpoint is generally available.
7.  Re-read the brief and ask whether it can reject a paragraph. A section on dashboard colour choices is now clearly out of scope.

The workshop produces a one-page brief, not a table of contents. The outline follows only after the owner accepts the boundary. The brief is then used in review: a proposed section must serve the analyst outcome or be rejected, regardless of how interesting it is. This is the operating difference between a decision record and a wish list. It also prepares the profile in Chapter 3: see <a href="ch03-profiles-and-exceptions.md#sec-profiles" class="quarto-xref">Chapter 3</a> for the section elements that make the accepted boundary visible in the prose.

> [!NOTE]
>
> ### Review Checklist
>
> - Does the brief name a reader, a situation and an observable outcome?
> - Does it list at least one attractive subject as an explicit non-goal?
> - Is one person accountable for scope and one different person able to review?
> - Is the evidence method defined before drafting?
> - Is the change trigger recorded?
> - Can the brief reject a plausible out-of-scope section?

## 2.5 Further Reading

- ISO/IEC/IEEE 29148:2018, *Systems and software engineering — Life cycle processes — Requirements engineering*: <https://www.iso.org/standard/72089.html> — primary standard for stakeholder needs, requirements quality and traceability.
- Diátaxis, *A systematic framework for technical documentation authoring*: <https://diataxis.fr/> — primary framework for matching documentation form to a reader’s need.
- Google, *Developer Documentation Style Guide*: <https://developers.google.com/style> — primary style guidance for audience, terminology and scannable technical prose.
- Write the Docs, *Documentation Guide*: <https://www.writethedocs.org/guide/> — practitioner guidance on documentation ownership, structure and maintenance.

---

← [1. Why Handbooks Fail](ch01-why-handbooks-fail.md) · [Contents](../../README.md) · [3. Profiles and Exceptions](ch03-profiles-and-exceptions.md) →
