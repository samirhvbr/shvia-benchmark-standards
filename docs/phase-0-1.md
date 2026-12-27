# Phase 0.1 editorial record

> **Status:** `HISTORICAL` · December 27, 2026 · Repository release `0.1.0`

This record identifies a pair of proposals for subsequent review. It documents
editorial checks only. Phase 0.2 has not started. Neither proposal has been
approved, and no benchmark was implemented or run.

## Review inputs

Resolve `0.1.0` to its commit and read both files from that tree. The digests
cover the original UTF-8 file bytes with LF line endings.

| Working draft | Revision | SHA-256 |
|---|---|---|
| [Constitution](../.continue/phase-0/CONSTITUTION.md) | `0.1.0-C1` | `8e6409e6caa20084b3b3d4a636857e9096450bab13e377e1b495876b677f315a` |
| [Scientific Handbook](../.continue/phase-0/SCIENTIFIC-HANDBOOK.md) | `0.1.0-H1` | `b60ab06ddfe76fc424d8e9d531dca21d26d02cb8ec3eb6793db73d7384cd29e5` |

```bash
git rev-parse '0.1.0^{commit}'
git show 0.1.0:.continue/phase-0/CONSTITUTION.md | sha256sum
git show 0.1.0:.continue/phase-0/SCIENTIFIC-HANDBOOK.md | sha256sum
```

The [queue](../.continue/README.md) identifies the pending work. Review
inputs within the two files include decisions D1–D4, the evidence matrix
in appendix H, the manual recalculation in G, the blank opinion form in E
and the primary references in H9. A future opinion should identify the
reviewed commit, the reviewer's independence, evidence for each finding
and the specific changes required before adoption.

## Internal editorial checks

These are hypothetical cases used to check the text for consistency.
They are not reports about products or people.

| Case | Provisions checked | Expected decision and evidence |
|---|---|---|
| Product developed by the project | C02–C03, H1.1, H8.1 | Record affiliations and external mandates. Without an eligible reviewer and editor, block the study. Reserve any appeal for a separate external adjudicator. |
| Remote model discontinued | C05–C08, H4.2–H4.4, H7 | Keep a dated availability record and a separate finding on recalculation. End current comparisons that require the live service. A successor cannot inherit the result. |
| Error after publication | C08–C10, H6.1–H6.3, H8, F | Trace affected outputs, suspend dependent positions, publish a linked correction or retraction and require verification before reinstatement. Keep an exposure notice safe to read. |
| Independent reproduction conflicts with the original | C05, C08–C10, H4.3, H8.2 | Check identity and prespecified margins, preserve both findings and refer disputed evidence to an uninvolved reviewer. An exact offline match can coexist with a divergent new run. |

The matrix covers C01 through C12. For the synthetic example, 13 attempts
produce 12 scored rounds. The counts are 5/6 and 4/6. Subtracting the
unrounded fractions gives 16.67 percentage points after rounding. Total
time is 18 and 15 seconds, including one interrupted second in the first
total. Both the class counts and the missing-round bounds were checked.

## Sources and limits

The [maintenance baseline](repodocs.md) identifies the repodocs revision.
The related projects linked in the [README](../README.md) provided context
only. The ACM policy was read through its indexed text. Direct HTTP access
returned 403. The ACM SIGSIM PADS 2023 page corroborated the policy link
and version. The FAIR article, NIST methods and Debian manuals were checked
for the cited concepts. The repository reporting address matches the
published fleet policy. Mailbox monitoring was not tested.
