# Phase 0.4 consolidation

> **Status:** `HISTORICAL` · December 27, 2026 · Repository release `0.2.0`

The editor revised two proposals after checking the complete author
assessment and two separate AI-assisted reviews. Both texts remain
`PROPOSED`, without an effective date. The [queue](../.continue/README.md)
identifies the next review. No audit, human approval, badge or empirical
benchmark result is included.

## Revision identity

The [0.1 record](phase-0-1.md) fixes the original pair at
[`0.1.0`](https://github.com/samirhvbr/shvia-benchmark-standards/tree/6d7a588e310b8eb2631c60756f6d216b31d1b858). Both files were unchanged at the
[pre-edit revision](https://github.com/samirhvbr/shvia-benchmark-standards/tree/ce10963767008a1dbe6910e53ca0ac3d6ccfa218).
The [draft diff](https://github.com/samirhvbr/shvia-benchmark-standards/compare/ce10963767008a1dbe6910e53ca0ac3d6ccfa218...8a157025fe45e7fe214cc9ddfbcc758186c53639)
contains the scientific revisions. The following publication commit only
records the handoff. Use the commit identified by tag `0.2.0` for the full delivery.

| Proposed text | Reviewed → revised | SHA-256 of revised bytes |
|---|---|---|
| [Constitution](../.continue/phase-0/CONSTITUTION.md) | `0.1.0-C1` → `0.2.0-C2` | `5736fb50a320a4f99f2ca02e03db7fb639f0b08bc9a6af57cd96fc20e7dc6ad4` |
| [Scientific Handbook](../.continue/phase-0/SCIENTIFIC-HANDBOOK.md) | `0.1.0-H1` → `0.2.0-H2` | `14b691735942bc69c3816a2d70be2db87cf892e3fe050cf01a88aee01e573afe` |

## Coverage

The original author contributed `AUTO02` and participated in editing.
Only `REV02` identifies the separate scientific review. `REV03` examined
governance, impartiality and reproducibility. Separate sessions, input
records and reviewer declarations support this distinction. They cannot
prove absolute isolation or institutional independence. The reviewers
retrieved complete drafts at the pinned commit after truncated previews.
The scientific reviewer had already seen parts of the authors' crosswalk.

| Source | Findings | Actions from findings + additional items | Reasoned decisions | Applied and verified | Already covered | Validation pending | Owner action |
|---|---:|---:|---:|---:|---:|---:|---:|
| AUTO02 | 7 | 21 + 14 | 35/35 (100%) | 28 | 3 | 0 | 4 |
| REV02 | 6 | 16 + 13 | 29/29 (100%) | 24 | 1 | 0 | 4 |
| REV03 | 13 | 40 + 16 | 56/56 (100%) | 43 | 1 | 8 | 4 |
| Total | 26 | 77 + 43 | 120/120 (100%) | 95 | 5 | 8 | 12 |

The 26 findings include 12 high, 11 medium and three low ratings.
No reviewer reported a critical finding. The 120 decisions include seven
direct duplicates, six in the verified column. This leaves 89 distinct
verified actions. Changes below combine related actions. Eight entries
require evidence from operations. The 12 owner entries address four
questions raised by all three sources. No recommendation was rejected.

The 38 groups include five unique to the author, seven unique to the
science reviewer and twelve unique to the governance reviewer. Nine
involved all three sources. One involved only the two separate reviewers.
The author shared two further groups with each reviewer. Sources agreed
on limits for hidden model versions and the need to record adjudication.
The scientific review favored the original Constitution. The governance
review required revision. The editor changed the constitutional rules
where the decision maker, right to challenge or validity of a rank would
otherwise depend on an unstated choice. No two requested remedies proved
mutually exclusive.

## Decisions

IDs identify editorial changes. C numbers denote articles, H numbers denote
Handbook sections, and standalone letters denote appendices. The evidence
column identifies checks below. D1–D4 remain proposals for human action.

| Change | Sections | Decision | Checks |
|---|---|---|---|
| CONS04-001 | C02, H1.1, H6.4, A/D/E | Record interests before each decision, including changes in funding | T12 |
| CONS04-002 | C03, C09, H1.1, H8.1 | Separate challenges to conduct from reconsideration of the merits | T10 T13 |
| CONS04-003 | C09, H1.1–1.2, H8.1, A/D | Require working appeal channels before admission and during publication | T11 |
| CONS04-004 | C03, H1.1, H2.2, A–C | Screen all three adjudicators and replace compromised votes | T04 T10 |
| CONS04-005 | H2.2, H6.1, A–E | Freeze votes before disclosure and report sensitivity to defensible alternatives | T04 |
| CONS04-006 | H2.2, H5.1, H6.1, A–C/E | Validate automated judges separately from replaying their decisions | T04 T08 |
| CONS04-007 | H2.1, H6.3, A/D | Reconcile initial candidates with the final cohort | T10 |
| CONS04-008 | H1.2, H2.1, H3.1, H6, A/C/D | Separate unused reserves from missing required rounds | T05 |
| CONS04-009 | C04, H2.1, A | Distinguish planned stopping from data-driven changes | T05 |
| CONS04-010 | H2.4, H3.1–3.2, H5.2, A/C/D | Specify which attempts count for each measure | T01 T03 T05 |
| CONS04-011 | H3.3, H6.1–6.3, A/C/D | Match every contrast to the quantity used for ranking | T02 T06 |
| CONS04-012 | H2.2–2.3, H3.3, H6.1, A | Keep dependent observations together across strata | T02 |
| CONS04-013 | H3.4, H6.3, A/D | Expose differences in case weights across index components | T06 |
| CONS04-014 | H2.3, H4.4, H5.1, B/C/E | Limit service and model claims to the identity supported by evidence | T07 T14 |
| CONS04-015 | H4.1–4.3, H7, A/E | Separate numerical agreement from confirmation of a substantive claim | T07 |
| CONS04-016 | H5.3, H6.4, B | Require recoverable inputs and an offline check at handover | T08 T15 |
| CONS04-017 | H6.1–6.2, C/D/E | Trace published values back to their observations without a live service | T01 T08 |
| CONS04-018 | C08, H6.3, H8.2, D/F | Suspend all ranks when the cohort changes | T09 T15 T16 |
| CONS04-019 | H6.4, A/D | Track disclosure deadlines and sponsor requests | T12 |
| CONS04-020 | H7, D/F | Define expiration, withdrawal and renewal for all six proposed badges | T17 T16 |
| CONS04-021 | H7 | Require a separate check of peer review evidence | T17 |
| CONS04-022 | C09, H8.1, F | Start common response periods after the last documented receipt | T11 T13 |
| CONS04-023 | H4.4, H8.2, E/F | Keep conflicting evidence visible after service retirement | T14 |
| CONS04-024 | H8.2, D/F | Recheck linked outputs before reinstatement | T15 T16 |
| CONS04-025 | C12, H1.3, E | Separate scientific approval, equivalence checks and ratification | T18 |
| CONS04-026 | H1.3, A, Appendix H/C11 | Route substantive conflicts through the amendment process | T18 |
| CONS04-027 | D1–D4 | Identify the evidence still needed for four owner decisions | T18 |
| CONS04-028 | G.3 → G.3–G.4 | Add a reverse lookup to the unchanged SUP-1 example | T01 |
| CONS04-029 | G → G.5, A–C | Add worked examples for adjudication and conditional rounds | T04 T05 |
| CONS04-030 | Appendix H/C01–C12 | Identify evidence, decision makers and remedies for each article | T19 |
| CONS04-031 | H9 | Disclose limits on rechecking primary sources | T20 |
| CONS04-032 | Both histories, indexes, queue and record | Preserve the baseline and identify the audit handoff | T21 |

## Checks

These are documentary applications and offline arithmetic on invented inputs.
No operating environment, live judge, storage service or institutional
appointment was certified.

| Check | Expected behavior and observed outcome |
|---|---|
| T01 | Rebuilding SUP-1 from labels and outputs in both revisions gave 13 attempts for 12 rounds. X03a contributed one second and two cents to resource use. X03b scored once. X and Y scored 5/6 and 4/6. The exact difference rounded to 16.67 percentage points. Totals were 18 and 15 seconds and BRL 0.36 and 0.30. With no repeated rounds, consistency was undefined. |
| T02–T03 | The author’s examples gave lower contrast bounds of −34.19 and a spurious +19.15 points when two independent cases were counted as ten. The time advantage was −1 second per round and +1 per case. Two matching classes and one unknown outcome left consistency incomplete. A terminal system failure instead gave 1/3. |
| T04–T05 | Two additional readings recovered the same votes, weights, eligibility and deadlines. Alternative references ranged from 4/6 versus 2/6 to the reverse. Four activated pairs gave 100% and 75%. Eight required pairs with four missing gave bounds of 50–100% and 37.5–87.5%, with no official rank. The examples now name the activation decision maker and identify the interrupted arm. |
| T06–T07 | The science reviewer’s separate example gave −10.24 points for four cases and a spurious +33.16 for twenty copies. Including the interrupted attempt gave 5.50 versus 5 seconds per round, compared with 5 versus 7 per case. The illustrative index reversed order. A between-study interval strictly inside ±5 can support numerical compatibility while both claims remain inconclusive. Touching +5 fails that test. |
| T08–T09 | The frozen example can be recalculated without credentials, private systems, API calls or model tokens. Removing either end of a three-member list suspended all ranks. Independently supported measurements could remain available. |
| T10 · In-house product | Exchanging names preserved the result and personal disqualifications. A related product still required external decision makers even when a competitor led. |
| T11–T12 · Sponsor | An informal request to delay publication did not change the deadline. A contractual veto blocked admission. A single missed notification triggered fallback delivery. Loss of verified access blocked official publication and affected ranks. |
| T13 · Appeal | With only the original decision maker available, the appeal remained open. A June 1 filing without full delivery by June 6 triggered escalation June 7. Receipts on June 2 and 8 set June 23 as the deadline. New evidence received by both parties by June 12 moved it to June 27. |
| T14 · Discontinued service | A correct historical calculation could coexist with a divergent new execution. A successor could not inherit the original result. |
| T15 · Withdrawal | Loss of an essential input invalidated dependent numbers and the ranking. No automatic promotion or synthetic replacement was allowed. |
| T16–T17 · Erratum | Rechecking the order included third parties. For each of the six badges, expiration triggered review, loss of a requirement triggered withdrawal and correction triggered reassessment. A new edition started with zero badges. |
| T18–T19 | The twelve article rows now distinguish missing documentation, substantive conflicts and conditional actions. No authorization means no start. An unused right of reply does not require reopening. A correction requires independent review. |
| T20–T21 | The editor checked links, headings, tables, history, source coverage and change origins. [H9](../.continue/phase-0/SCIENTIFIC-HANDBOOK.md#h9-fontes-e-alcance) records the limits on rechecking the full ACM policy and FAIR article. |

## Open risks

The high-risk recovery requirements now have proposed procedures. Recovery
of a real package and its dependencies, transfer to a new custodian and
withdrawal across copies still require demonstrations. No current evidence
establishes operational independence, channel availability, judge validity
or badge eligibility. A later audit must test the decisions against the
three original assessments and trace every change in reverse.

[D1–D4](../.continue/phase-0/CONSTITUTION.md#decisões-institucionais-pendentes)
reserve appointments and succession, tested channels and time limits,
custody and rights, and adoption, translations, transition and badge rules
for human decisions. No official ranking can rely on these proposals.
