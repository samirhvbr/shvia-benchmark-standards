# Phase 0.4 consolidation

> **Status:** `HISTORICAL` · December 27, 2026 · Second submission · Release `0.4.0`

**Both revised drafts await a new independent audit.** The first
[audit](phase-0-5-a.md) returned the pair because a failed round on an
item without a defensible key could receive two different scores. The
editor resolved that ambiguity, revised the decision index and repeated
the reading exercise. Neither draft is in force.

## Revision identity

The [original record](phase-0-1.md) identifies C1 and H1 at `0.1.0`.
The [first consolidation](https://github.com/samirhvbr/shvia-benchmark-standards/blob/606f2349eeabc25ea43631ac347dcdef762d6293/docs/phase-0-4.md) identifies
C2 and H2 at `0.2.0`. The [audit release](https://github.com/samirhvbr/shvia-benchmark-standards/tree/d1f83a62fde329e9cf1732830632717fef4491a9)
preserved those exact bytes. Its verdict on C2 does not extend to C3.

The [first correction](https://github.com/samirhvbr/shvia-benchmark-standards/commit/5f388b1a3391b3e2815ad0e62eb22d6ddadcc81a) addresses the high-severity
scoring issue. The [second](https://github.com/samirhvbr/shvia-benchmark-standards/commit/8fca31d88d8fe73fbd9e27060eacad593dfae6ba) clarifies when
authorization is due and where the disclosure rule applies. The [third](https://github.com/samirhvbr/shvia-benchmark-standards/commit/56e8389459ed4d22018ce37c555b179e31d188f6)
records the form links and individual votes clarified after the first
reading of this revision. The
[changes](https://github.com/samirhvbr/shvia-benchmark-standards/compare/d1f83a62fde329e9cf1732830632717fef4491a9...56e8389459ed4d22018ce37c555b179e31d188f6) establish the draft bytes below.
The final publication commit at `0.4.0` adds the review record and handoff.
Use that release commit to identify the submission as a whole.

| Proposal at the third correction | Revision | SHA-256 |
|---|---|---|
| [Constitution](https://github.com/samirhvbr/shvia-benchmark-standards/blob/56e8389459ed4d22018ce37c555b179e31d188f6/.continue/phase-0/CONSTITUTION.md) | `0.2.0-C2` → `0.4.0-C3` | `f36b997cb4ccd4bfb8a2eb1926bbe4b9268a7faf004fe23655cf8970f725160a` |
| [Scientific Handbook](https://github.com/samirhvbr/shvia-benchmark-standards/blob/56e8389459ed4d22018ce37c555b179e31d188f6/.continue/phase-0/SCIENTIFIC-HANDBOOK.md) | `0.2.0-H2` → `0.4.0-H3` | `144ccf9ce5610482989f7ef9b4a591e68926af9f0796674cf78b76a4ef72cfa6` |

## Responses to the first audit

These are editorial responses. The [next auditor](../.continue/phase-0/REVIEW-PLAN.md#05-a-new-audit)
must assess each response against the original objection.

| Objection | Change and evidence | What remains to verify |
|---|---|---|
| AUD05A-001 · High | CONS04-038, T22. For accuracy the common key takes precedence over terminal status. Keep the denominator, observed resources and independently evaluable pairs. The first auditor supplied the combined counterexample. | Replay [G.6](https://github.com/samirhvbr/shvia-benchmark-standards/blob/56e8389459ed4d22018ce37c555b179e31d188f6/.continue/phase-0/SCIENTIFIC-HANDBOOK.md#L632-L643), including a valid class on only one side. |
| AUD05A-002 · Medium | CONS04-033–037, T23. Separate five decisions inside shared diff blocks. Map each to its own reason below. | Check each passage independently of adjacent edits. |
| AUD05A-003 · Medium | CONS04-012, 015, 021, 023, 026, 030 and 039. Correct the actor, evidence and form links in both directions. | Rebuild the 238 action-to-change links. Test meaning as well as membership. |
| AUD05A-004 · Medium | CONS04-039, T24. Two new readers examined C3 and H3. The first correction establishes priority only for this revision. | Two claims about earlier work order remain unconfirmed and are excluded from verified counts. |
| AUD05A-005 · Low | CONS04-030 and 039. One disclosure request adds a separate qualification about G. Treat it as complementary. Point C06 to H6.4 and repair the formatting of T02, T06 and T20. | Reconcile the revised duplicate count without adding an action. |

### Why the five passages changed

| ID | Editorial basis | Where to check |
|---|---|---|
| CONS04-033 | The first version required registration before the first attempt. A reference only to the first observation could leave an opening after an interrupted attempt. Registration and authorization must precede both events. | [C71](https://github.com/samirhvbr/shvia-benchmark-standards/blob/56e8389459ed4d22018ce37c555b179e31d188f6/.continue/phase-0/CONSTITUTION.md#L71) · [H48](https://github.com/samirhvbr/shvia-benchmark-standards/blob/56e8389459ed4d22018ce37c555b179e31d188f6/.continue/phase-0/SCIENTIFIC-HANDBOOK.md#L48) · [H70](https://github.com/samirhvbr/shvia-benchmark-standards/blob/56e8389459ed4d22018ce37c555b179e31d188f6/.continue/phase-0/SCIENTIFIC-HANDBOOK.md#L70) · [H426](https://github.com/samirhvbr/shvia-benchmark-standards/blob/56e8389459ed4d22018ce37c555b179e31d188f6/.continue/phase-0/SCIENTIFIC-HANDBOOK.md#L426) · [H431](https://github.com/samirhvbr/shvia-benchmark-standards/blob/56e8389459ed4d22018ce37c555b179e31d188f6/.continue/phase-0/SCIENTIFIC-HANDBOOK.md#L431) · [H448](https://github.com/samirhvbr/shvia-benchmark-standards/blob/56e8389459ed4d22018ce37c555b179e31d188f6/.continue/phase-0/SCIENTIFIC-HANDBOOK.md#L448) · [H492](https://github.com/samirhvbr/shvia-benchmark-standards/blob/56e8389459ed4d22018ce37c555b179e31d188f6/.continue/phase-0/SCIENTIFIC-HANDBOOK.md#L492) · [H654](https://github.com/samirhvbr/shvia-benchmark-standards/blob/56e8389459ed4d22018ce37c555b179e31d188f6/.continue/phase-0/SCIENTIFIC-HANDBOOK.md#L654) |
| CONS04-034 | A study-specific tiebreaker could contradict the existing competition ranking rule. An exact tie at the top still gives ranks 1, 1, 3. | [H74](https://github.com/samirhvbr/shvia-benchmark-standards/blob/56e8389459ed4d22018ce37c555b179e31d188f6/.continue/phase-0/SCIENTIFIC-HANDBOOK.md#L74) · [H318](https://github.com/samirhvbr/shvia-benchmark-standards/blob/56e8389459ed4d22018ce37c555b179e31d188f6/.continue/phase-0/SCIENTIFIC-HANDBOOK.md#L318) |
| CONS04-035 | When an exposure check is infeasible, the claim that cases were unseen still lacks evidence. | [H88](https://github.com/samirhvbr/shvia-benchmark-standards/blob/56e8389459ed4d22018ce37c555b179e31d188f6/.continue/phase-0/SCIENTIFIC-HANDBOOK.md#L88) |
| CONS04-036 | An average of repeated outcomes can equal 1/2. It cannot serve as a single binary outcome for [exact binomial inversion](https://www.itl.nist.gov/div898/handbook/prc/section2/prc241.htm). Paired differences need a contrast-specific analysis. | [H164](https://github.com/samirhvbr/shvia-benchmark-standards/blob/56e8389459ed4d22018ce37c555b179e31d188f6/.continue/phase-0/SCIENTIFIC-HANDBOOK.md#L164) |
| CONS04-037 | The [Bonferroni bound](https://www.itl.nist.gov/div898/handbook/prc/section4/prc473.htm) permits higher marginal coverage. For three comparisons and 5% family risk the floor is 59/60. | [H166](https://github.com/samirhvbr/shvia-benchmark-standards/blob/56e8389459ed4d22018ce37c555b179e31d188f6/.continue/phase-0/SCIENTIFIC-HANDBOOK.md#L166) |

### Reading the corrected index

Line prefixes C and H in these links identify the two files at the
third correction. Section labels in the decision table refer to the
articles, procedures and forms themselves.

- **CONS04-023 and 030.** A disputed opinion in a divergent reproduction
  requires a new reviewer independent of both studies in [H232](https://github.com/samirhvbr/shvia-benchmark-standards/blob/56e8389459ed4d22018ce37c555b179e31d188f6/.continue/phase-0/SCIENTIFIC-HANDBOOK.md#L232),
  [H398–401](https://github.com/samirhvbr/shvia-benchmark-standards/blob/56e8389459ed4d22018ce37c555b179e31d188f6/.continue/phase-0/SCIENTIFIC-HANDBOOK.md#L398-L401) and [H653](https://github.com/samirhvbr/shvia-benchmark-standards/blob/56e8389459ed4d22018ce37c555b179e31d188f6/.continue/phase-0/SCIENTIFIC-HANDBOOK.md#L653). T14 tests that act.
  CONS04-021 concerns the separate peer review badge check in [H356](https://github.com/samirhvbr/shvia-benchmark-standards/blob/56e8389459ed4d22018ce37c555b179e31d188f6/.continue/phase-0/SCIENTIFIC-HANDBOOK.md#L356).
- **CONS04-012.** Follow the group and stratum from [H87](https://github.com/samirhvbr/shvia-benchmark-standards/blob/56e8389459ed4d22018ce37c555b179e31d188f6/.continue/phase-0/SCIENTIFIC-HANDBOOK.md#L87) to
  [H297](https://github.com/samirhvbr/shvia-benchmark-standards/blob/56e8389459ed4d22018ce37c555b179e31d188f6/.continue/phase-0/SCIENTIFIC-HANDBOOK.md#L297) and [H444](https://github.com/samirhvbr/shvia-benchmark-standards/blob/56e8389459ed4d22018ce37c555b179e31d188f6/.continue/phase-0/SCIENTIFIC-HANDBOOK.md#L444). Service attribution in [H105](https://github.com/samirhvbr/shvia-benchmark-standards/blob/56e8389459ed4d22018ce37c555b179e31d188f6/.continue/phase-0/SCIENTIFIC-HANDBOOK.md#L105) belongs to 014.
- **CONS04-015.** The reproduction badge distinguishes numerical
  compatibility from confirmation in [H344](https://github.com/samirhvbr/shvia-benchmark-standards/blob/56e8389459ed4d22018ce37c555b179e31d188f6/.continue/phase-0/SCIENTIFIC-HANDBOOK.md#L344) and [H356](https://github.com/samirhvbr/shvia-benchmark-standards/blob/56e8389459ed4d22018ce37c555b179e31d188f6/.continue/phase-0/SCIENTIFIC-HANDBOOK.md#L356).
  The validity terms in [H358](https://github.com/samirhvbr/shvia-benchmark-standards/blob/56e8389459ed4d22018ce37c555b179e31d188f6/.continue/phase-0/SCIENTIFIC-HANDBOOK.md#L358) belong to 020.
- **CONS04-026 and 030.** The prior authority field in [H431](https://github.com/samirhvbr/shvia-benchmark-standards/blob/56e8389459ed4d22018ce37c555b179e31d188f6/.continue/phase-0/SCIENTIFIC-HANDBOOK.md#L431) supports
  the version check. The new study key there and the timing in form D belong to 033.
  [H58](https://github.com/samirhvbr/shvia-benchmark-standards/blob/56e8389459ed4d22018ce37c555b179e31d188f6/.continue/phase-0/SCIENTIFIC-HANDBOOK.md#L58) and [H661](https://github.com/samirhvbr/shvia-benchmark-standards/blob/56e8389459ed4d22018ce37c555b179e31d188f6/.continue/phase-0/SCIENTIFIC-HANDBOOK.md#L661) distinguish a missing record from a substantive conflict.
- **CONS04-019 and 030.** The editor follows up and suspends affected ranks
  in [H328](https://github.com/samirhvbr/shvia-benchmark-standards/blob/56e8389459ed4d22018ce37c555b179e31d188f6/.continue/phase-0/SCIENTIFIC-HANDBOOK.md#L328). The crosswalk in [H656](https://github.com/samirhvbr/shvia-benchmark-standards/blob/56e8389459ed4d22018ce37c555b179e31d188f6/.continue/phase-0/SCIENTIFIC-HANDBOOK.md#L656)
  points to H6.4 and identifies G as illustrative.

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
| REV02 | 6 | 16 + 13 | 29/29 (100%) | 23 | 1 | 1 | 4 |
| REV03 | 13 | 40 + 16 | 56/56 (100%) | 42 | 1 | 9 | 4 |
| Total | 26 | 77 + 43 | 120/120 (100%) | 93 | 5 | 10 | 12 |

The 26 findings include 12 high, 11 medium and three low ratings.
No source classified a finding as critical. The editor accepted 108
actions and referred 12 to the owner. None were rejected or partially
accepted. The 120 rows comprise 9 unique, 23 convergent, 82 complementary
and 6 duplicate requests. Five duplicates repeat verified corrections.
One repeats a safeguard already present. The result is **88 distinct
verified corrections**, four distinct prior safeguards, ten pending
validations and twelve referrals, or 114 distinct requests.

The first edition counted seven duplicates and claimed 95 verified rows.
The auditor confirmed 89 of those rows and separately reconstructed 121
actions using a different grouping. This edition keeps the original 120
decision IDs. REV03-012.g shares the disclosure duty in REV02-006.b and
also asks that G be labeled illustrative. It remains one checklist item.
Two historical claims moved to pending validation, separately from the
eight operational checks. The new counts describe editorial verification.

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
| CONS04-002 | C03, C09, H1.1, H8.1, A | Separate challenges to conduct from reconsideration of the merits | T10 T13 |
| CONS04-003 | C09, H1.1–1.2, H6.4, H8.1, A/D | Require working appeal channels before admission and during publication | T11 |
| CONS04-004 | C03, H1.1, H2.2, A–C | Screen all three adjudicators and replace compromised votes | T04 T10 |
| CONS04-005 | H2.2, H6.1, A–E | Freeze votes before disclosure and report sensitivity to defensible alternatives | T04 T22 |
| CONS04-006 | H2.2, H5.1, H6.1, A–C/E | Validate automated judges separately from replaying their decisions | T04 T08 |
| CONS04-007 | H1.2, H2.1, H6.3, A/D | Reconcile initial candidates with the final cohort | T10 |
| CONS04-008 | H1.2, H2.1, H2.4, H3.1, H6.1/6.3, A/C/D | Separate unused reserves from missing required rounds | T05 |
| CONS04-009 | C04, H2.1, A | Distinguish planned stopping from data-driven changes | T05 |
| CONS04-010 | H2.4, H3.1–3.2, H5.2, H6.3, A/C/D | Specify which attempts count for each measure | T01 T03 T05 T22 |
| CONS04-011 | H3.1, H3.3, H6.1–6.3, A/C/D | Match every contrast to the quantity used for ranking | T02 T06 |
| CONS04-012 | H2.2, H3.3, H6.1, A | Keep dependent observations together across strata | T02 T23 |
| CONS04-013 | H3.4, H6.3, A/D | Expose differences in case weights across index components | T06 |
| CONS04-014 | H2.3, H4.4, H5.1, B/C/E | Limit service and model claims to the identity supported by evidence | T07 T14 |
| CONS04-015 | H4.2–4.3, H7, A/E | Separate numerical agreement from confirmation of a substantive claim | T07 T23 |
| CONS04-016 | H1.2, H5.3, H6.4, A/B | Require recoverable inputs and an offline check at handover | T08 T15 |
| CONS04-017 | H4.1, H5.1, H6.1–6.2, C/D/E | Trace published values back to their observations without a live service | T01 T08 T23 |
| CONS04-018 | C08, H6.1/6.3, H8.2, D/F | Suspend all ranks when the cohort changes | T09 T15 T16 |
| CONS04-019 | H6.4, A/D | Track disclosure deadlines and sponsor requests | T12 |
| CONS04-020 | H7, D/F | Define expiration, withdrawal and renewal for all six proposed badges | T17 T16 |
| CONS04-021 | H7 | Require a separate check of peer review evidence | T17 T23 |
| CONS04-022 | C09, H8.1, F | Start common response periods after the last documented receipt | T11 T13 |
| CONS04-023 | H4.3–4.4, H8.2, E/F | Require a new reviewer independent of both studies when conflicting reproductions put the original opinion in dispute | T14 T23 |
| CONS04-024 | H8.2, D/F | Recheck linked outputs before reinstatement | T15 T16 |
| CONS04-025 | C12, H1.3, E | Separate scientific approval, equivalence checks and ratification | T18 |
| CONS04-026 | H1.3, Appendix H/C11 | Route substantive conflicts through the amendment process | T18 T23 |
| CONS04-027 | D1–D4 | Identify the evidence still needed for four owner decisions | T18 |
| CONS04-028 | G.3 → G.3–G.4 | Add a reverse lookup to the unchanged SUP-1 example | T01 T06 |
| CONS04-029 | G → G.5 | Add worked examples for adjudication and conditional rounds | T04 T05 |
| CONS04-030 | Appendix H/C01–C12 | Identify evidence, decision makers and remedies for each article | T19 T23 |
| CONS04-031 | H9 | Disclose limits on rechecking primary sources | T20 |
| CONS04-032 | Draft histories, indexes and queue | Preserve the baseline and identify the audit handoff | T21 T24 |
| CONS04-033 | C04, H1.2, H2.1, A/D, Appendix H/C04 | Register the protocol and authorize the study before the first attempt or observation | T19 T22 |
| CONS04-034 | H2.1, H6.3 | Use the common ranking rule for ties | T06 T23 |
| CONS04-035 | H2.2 | Report infeasible exposure checks and limit novelty claims | T23 |
| CONS04-036 | H3.3 | Restrict exact binomial inversion to eligible indicators and evaluate paired contrasts directly | T02 T06 T20 T23 |
| CONS04-037 | H3.3 | Treat the Bonferroni confidence level as a lower bound | T06 T20 T23 |
| CONS04-038 | H2.2, H2.4, H3.1–3.2, H6.3, A/C/D, G → G.6 | Leave accuracy missing for every arm without a defensible key, preserving observed resource use | T01 T03 T04 T05 T22 |
| CONS04-039 | Consolidation record and evidence | Correct decision links, narrow historical claims and record paired reader evidence | T21 T22 T23 T24 |
| CONS04-040 | 0.5-B plan, C12 unchanged | Track public consultation and separate C12 decisions for each instrument | T18 T24 |

Of these 40 entries, 34 implement or document specific source actions.
Six cover editorial or planning decisions outside the action counts.
The first 32 IDs retain their original subjects. Entries 033–037 explain
distinct decisions within earlier edits, including the timing clarification
in C3 and H3. Entries 038–040 track scoring, evidence and the C12 plan.

## Checks

These are documentary applications and offline arithmetic on invented inputs.
No operating environment, live judge, storage service or institutional
appointment was certified.

| Check | Expected behavior and observed outcome |
|---|---|
| T01 | Rebuilding SUP-1 from labels and outputs in all three revisions gave 13 attempts for 12 rounds. X03a contributed one second and two cents to resource use. X03b scored once. X and Y scored 5/6 and 4/6. The exact difference rounded to 16.67 percentage points. Totals were 18 and 15 seconds and BRL 0.36 and 0.30. With no repeated rounds, consistency was undefined. |
| T02–T03 | The author’s examples gave lower contrast bounds of −34.19 and a spurious +19.15 points when two independent cases were counted as ten. The time advantage was −1 second per round and +1 per case. Two matching classes and one unknown outcome left consistency incomplete. A terminal system failure instead gave 1/3. |
| T04–T05 | J1 yielded 3/6 against 3/6 with the chosen key and ranged from 4/6 against 2/6 to the reverse. Four activated rounds per arm gave 100% and 75%. Eight required rounds with four missing gave bounds of 50–100% and 37.5–87.5% without an official point estimate or rank. Interrupting P05 preserved those bounds and raised observed spending from four to five for P. |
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
| T22 | On all six no-key variants, each arm attempted 2/2 and scored 1/2. X had bounds of 50–100% and Y 0–50%. Neither could rank on accuracy. Per-round time and cost were 4 and 5 respectively for X and Y at one currency unit per second. With a valid key and two timeouts the scores were 50% and 0%. Adding a third correct item to the one-class scenario yielded bounds of 2/3–1 and 1/3–2/3. |
| T23 | The five passages above have distinct reasons and targets. Each corrected location was checked against the action, actor and evidence required. |
| T24 | Both readers used the same draft bytes and questions. The record separates those results from editorial checks and unconfirmed history. The [0.5-B plan](../.continue/phase-0/REVIEW-PLAN.md#c12-evidence-for-each-instrument) lists evidence for each C12 act. |

### Scope of the paired reading

Two AI readers in separate sessions received the same proposed texts and
questions without the parent conversation. Each recorded input hashes,
prior participation, conflicts, limits and results separately. They
shared a platform and filesystem. The exercise tested whether readers
could apply the documents. It provides no institutional independence.

The same readers repeated the nine question sets on the final bytes.
The first pass raised two documentation gaps. A now reserves a study key,
the editor records authorization separately and D copies its ID and UTC
time without rewriting A. J1 specifies each uncontested vote and why W
did not vote on those items. The second pass reused each reader's own
earlier work. It was a regression check with prior exposure. One reader
flagged the older [change control field](https://github.com/samirhvbr/shvia-benchmark-standards/blob/56e8389459ed4d22018ce37c555b179e31d188f6/.continue/phase-0/SCIENTIFIC-HANDBOOK.md#L448).
Under the [form instructions](https://github.com/samirhvbr/shvia-benchmark-standards/blob/56e8389459ed4d22018ce37c555b179e31d188f6/.continue/phase-0/SCIENTIFIC-HANDBOOK.md#L426) it identifies
the separate start decision. A later decision cannot overwrite the deposit.

The readers agreed on the eight scoring cases, SUP-1, J1 and O1,
including the missing round after an interruption. They distinguished
resource use per case from resource use per round and checked the
governance scenarios. The editor checked the inventories, source links,
diff, references and release separately. The reading does not certify
every editorial check or reconstruct the first reading exercise.

REV02-S11 and REV03-S16 retain the evidence for current text and tests.
There is no contemporaneous record establishing whether the two
scientific and seven governance high-severity items came first in
the original consolidation. Their historical priority remains open.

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
