# Repository decisions

> **Status:** `ACTIVE` · Administrative decisions only.

Record the context, choice, consequences and date in sequence. Preserve
superseded entries and identify their successors.

## ADR-001 — Keep scientific adoption separate from publication

**Status:** `ACCEPTED` · December 27, 2026 · Repository scope

**Context.** Reviewers need a stable citation before any scientific authority
has approved the proposed texts. Both related projects already have their own
histories.

**Decision.** Maintain a separate public record on `master`. Use a single
version per delivery and publish an exact tag and release under the
[repository versioning rules](versioning.md). Keep each working draft in
one place in the tracked queue. Archive the maintenance baseline in the
[repodocs map](repodocs.md).

**Consequences.** A reviewer must identify the review commit and check each
document's status. Publishing a tag cannot appoint a reviewer, adopt a rule
or authorize an experiment. A later normative edition requires a separate
decision and a record of any changes from the reviewed text.
