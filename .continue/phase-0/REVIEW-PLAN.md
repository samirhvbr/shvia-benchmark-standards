# Remaining work for the phase 0 drafts

> **Status:** `PROPOSED` · December 27, 2026 · Planning only

[Return to the queue](../README.md) · [Review baseline](../../docs/phase-0-1.md)

Use the three-source versions of the planning documents for 0.4, 0.5-A
and 0.5-B. These are the copies labeled `(1)` in the original set. The
selection follows their content. The files share a modification date,
so the suffix alone cannot establish which came first.

| Stage | What identifies the selected version | Expected output |
|---|---|---|
| [0.4](#04-consolidation) | Tracks `AUTO02`, `REV02` and `REV03` separately | Revised drafts, private matrix and public summary |
| [0.5-A](#05-a-independent-audit) | Rebuilds all three inventories before reading the decisions | Audit with the exact revision in `REF_AUDITADA` or an explicit indication that it is unconfirmed |
| [0.5-B](#05-b-human-deliberation) | Checks `REF_AUDITADA` before recording a decision on the text | Private minutes tied to the audited revision |

The earlier variants remain in the editor's archive. The [input checklist](../README.md#before-04)
tracks the original reports needed to begin.

## 0.4 Consolidation

**Owner of the work** — scientific editor. The first task is to authenticate
the inputs. Leave the drafts untouched while an essential source is missing,
ambiguous or subject to unresolved independence concerns.

- [ ] Check tag `0.1.0`, both draft hashes and any changes since that tag.
  For each complete report, record provenance, date, reviewed revision,
  digest, verdicts, participation and limits. Separate declarations from
  facts the editor can verify.
- [ ] Inventory `REV02` and `REV03` separately before comparing either with
  `AUTO02`. Include recommendations in caveats and conclusions. Preserve
  original IDs. Map the author's `REV02-001` to `AUTO02-001` only in the
  decision matrix. The other reviewer's `REV02-001` keeps its own identity.
- [ ] Split distinct actions under one finding into stable subitems. Count
  the finding once and count only its actionable subitems as recommendations.
  Group related problems under `GRP04-*`. Preserve conflicts and duplicates,
  including direct links to the primary item. Assess evidence on its merits.
- [ ] For each recommendation, record the relationship to other items,
  the reasoned decision, and the implementation status separately. Link each
  change to its origins and verification evidence under `CONS04-*`. Explain
  every partial acceptance, rejection, deferral or claim of existing coverage.
- [ ] Keep both drafts in Brazilian Portuguese and `PROPOSED`. Preserve their
  history, distinguish the Handbook's appendix H from the private decision
  matrix, and leave D1–D4 for human deliberation.
- [ ] Complete the [verification checks](#verification-checks). Reconcile
  recommendations with justified decisions for each source and in total.
  Report verified fixes separately. Every recommendation needs a disposition,
  including open items.

**Handoff** — revised drafts, an identified revision and change history,
a private decision matrix with its source inventory, and a public English
summary of publishable decisions and checks. Keep private material out of
the summary. Give the auditor the three originals separately.

## 0.5-A Independent audit

**Owner of the work** — a new auditor who took no part in drafting,
reviewing or consolidating the texts. Work read-only, with full coverage.

- [ ] Declare participation and isolation limits. Rebuild each of the three
  inventories from the original reports and baseline drafts before reading
  the decisions or corrected text. Record any early exposure.
- [ ] Identify the exact 0.4 commit from handoff evidence. Compare the
  original, immediately preceding and corrected revisions. Distinguish
  unrelated changes and state the limits of any patch-only comparison.
- [ ] Trace each recommendation through its decision and evidence. Trace
  every change back to its sources. Check omissions, unsupported closures,
  duplicates, regressions and discrepancies in the public summary.
- [ ] Repeat the [verification checks](#verification-checks) independently.
  For each source, show justified decisions over all reconstructed
  recommendations, including omissions. Pool counts before dividing. Mark
  incomplete inventories as indeterminate. A complete inventory with no
  recommendations has no applicable rate.
- [ ] Record each objection under `AUD05A-*` with impact, evidence,
  required action and closure criteria. Separate technical issues from
  questions that need human authority.

**Handoff** — a private audit report identifying `REF_AUDITADA` by full
commit SHA or explicitly marking it unconfirmed. Give a verdict for each
draft and the pair. Return proven defects to 0.4. Where essential evidence
is missing, explain what would resolve an inconclusive verdict. Only work
with complete traceability and no technical blockers is ready for deliberation.

## 0.5-B Human deliberation

**Decision maker** — the competent human authority. The recorder documents
explicit statements in private minutes and leaves the inputs unchanged.

- [ ] Match the audit, decision matrix, draft revisions and exact commit.
  Keep affected text approvals on hold if the reference is unconfirmed or
  the audit requires further work. Identify independent institutional
  questions that remain answerable.
- [ ] Start with authority and conflicts. Review D1–D4 and each open
  objection. For every choice, record the options, consequences, evidence,
  authority and conditions under a stable `DEC05B-*` ID linked to its sources.
- [ ] Preserve partial decisions, deferrals, dissent and prior revisions.
  Keep unresolved matters open. Require a separate express decision for
  each eligible text under C03 and C12.
- [ ] Route substantive changes back through consolidation and audit.
  Record approval, equivalence, ratification, publication, effective date
  and transition as separate acts with their own evidence.

**Handoff** — minutes identifying the audited version, decisions, reverse
links, status of each draft and outstanding actions. Keep the minutes in
draft until the required confirmation is recorded.

## Verification checks

For 0.4 and again for 0.5-A, record the expected and observed result, evidence
and remaining uncertainty for each check.

- Review C01–C12, D1–D4, H1–H9, appendices A–H, cross-references and all
  six H7 seals.
- Recalculate SUP-1 from individual records, including interruptions,
  denominators and rounding. Repeat the two scientific reports' examples
  separately, including dependence, aggregation and missing observations.
- Revisit the six governance cases involving an in-house product and a
  competitor, sponsor pressure, a conflicted appeal, a discontinued model,
  withdrawal of sensitive data and an erratum affecting a seal.
- Distinguish offline recalculation from empirical reproduction. These
  document checks do not authorize experiments, adoption or certification.
