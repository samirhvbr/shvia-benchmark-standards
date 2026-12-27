# SHVIA Benchmark · Phase 0

> **Status:** `ACTIVE` · December 27, 2026 · Repository `0.1.1`

**Phase 0.4 is waiting for two complete reports.** All three assessments
are finished. The editor has checked the author's copy and still needs
the two other originals for verification. All three assessments recommend
revising the draft pair. Neither draft has been adopted.

[Reported results](#reported-results) · [Before 0.4](#before-04) · [Work plan](phase-0/REVIEW-PLAN.md) · [Drafts](#review-baseline)

## Progress

| Stage | State | Evidence or next action |
|---|---|---|
| 0.1 · Drafts | Published for review | [Editorial record and SHA-256 digests](../docs/phase-0-1.md) |
| 0.2 · Author assessment | Delivered | `AUTO02` · Original and copy match |
| 0.2 · Science and statistics | Delivered separately | `REV02` · Verify the report against the recorded digest |
| 0.3 · Governance, impartiality and reproducibility | Delivered separately | `REV03` · Compare the original and transfer copy |
| **0.4 · Consolidation** | **Waiting for input verification** | [Account for each recommendation](phase-0/REVIEW-PLAN.md#04-consolidation) |
| 0.5-A · Independent audit | Waiting for 0.4 | [Audit the exact revision in both directions](phase-0/REVIEW-PLAN.md#05-a-independent-audit) |
| 0.5-B · Human deliberation | Text decisions await the audit | [Record explicit decisions against the audited revision](phase-0/REVIEW-PLAN.md#05-b-human-deliberation) |

## Reported results

These figures come from the author's assessment and the final summaries of
the two separate AI-assisted reviews. The editor still needs to reconcile
the summaries with the complete reports.

| Source | Constitution | Handbook | Critical | High | Medium | Low | Total |
|---|---|---|---:|---:|---:|---:|---:|
| `AUTO02` | Favorable with reservations | Revision needed | 0 | 3 | 3 | 1 | 7 |
| `REV02` | Favorable | Revision needed | 0 | 2 | 3 | 1 | 6 |
| `REV03` | Revision needed | Revision needed | 0 | 7 | 5 | 1 | 13 |

The same issue may appear in several reports. Phase 0.4 will identify
overlaps and separate individual recommendations from the original findings.

## Before 0.4

- [x] Verify the two draft digests against the [0.1 record](../docs/phase-0-1.md).
- [x] Preserve the author's report as `AUTO02`. It cannot establish independent confirmation.
- [ ] Obtain the complete `REV02` report and match its SHA-256 digest to the reviewer's record.
- [ ] Obtain the complete `REV03` report and verify its SHA-256 digest against the original.
- [ ] Check the reviewed versions, authorship, independence statements and isolation limits before editing.

The 0.2 reports share a filename and may reuse finding IDs. Identify each
item by source, original ID and location. Only `REV02` denotes the separate
scientific review.

## Review baseline

Use [tag 0.1.0 at commit `6d7a588`](https://github.com/samirhvbr/shvia-benchmark-standards/tree/6d7a588e310b8eb2631c60756f6d216b31d1b858)
for both Brazilian Portuguese drafts. The queue update leaves these bytes unchanged.

| Draft | Revision | State |
|---|---|---|
| [Constitution](phase-0/CONSTITUTION.md) | `0.1.0-C1` | `PROPOSED` |
| [Scientific Handbook](phase-0/SCIENTIFIC-HANDBOOK.md) | `0.1.0-H1` | `PROPOSED` |

## Open decisions

[D1–D4](phase-0/CONSTITUTION.md#decisões-institucionais-pendentes) cover
appointments and conflicts, access and appeals, stewardship, and adoption.
All four remain open. Publication alone grants no mandate, seal or effective
date. The normative US English edition and final Brazilian Portuguese
translation await approval.

## Maintaining this queue

Update the affected row, its supporting evidence and the next action when a
handoff is verified. Keep complete reports, original prompts with personal
paths, the working decision matrix and private minutes outside this
repository under the [publication rules](../docs/security.md).

[Administrative decisions](../docs/decisions.md) · [Publication history](../CHANGELOG.md) · [Queue convention](https://github.com/samirhvbr/repodocs/blob/master/docs/conventions.md)
