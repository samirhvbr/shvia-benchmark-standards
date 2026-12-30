# SHVIA Benchmark

> **Status:** `PROPOSED` · Scientific governance under development.

This repository develops common rules for evaluating software quality and
defensive engineering. The goal is to let readers trace a claim to its evidence
and recalculate official results offline without private systems, API calls
or model tokens.

## Current proposals

**Phase 0.5-B remains open.** The preliminary discussion covered
[all 42 agenda items](.continue/phase-0/DELIBERATION.md). The December 30
[impact summary](docs/phase-0-5-b.md) accounts for the follow-up discussion.
Six topics still need independent evaluation. The [next steps](.continue/README.md)
are to establish who can act before the first appointment and assess
which proposals would require amendments. Phase 0.4 has not reopened.
Neither public consultation has started.

The AI-assisted [second audit](docs/phase-0-5-a-r2.md) found the
[revised proposals](docs/phase-0-4.md) at `0.4.0` ready for deliberation,
individually and together. The [first audit](docs/phase-0-5-a.md) also
used AI assistance and covered only the earlier pair. Each instrument
still requires an independent human technical opinion under C12.

- [Constitution](.continue/phase-0/CONSTITUTION.md) · `0.4.0-C3` · `PROPOSED`
- [Scientific Handbook](.continue/phase-0/SCIENTIFIC-HANDBOOK.md) · `0.4.0-H3` · `PROPOSED`

Read both working drafts in Brazilian Portuguese. The Constitution assigns
authority and accountability. The Handbook explains how to evaluate claims
and includes [a worked example](.continue/phase-0/SCIENTIFIC-HANDBOOK.md#g-exemplo-de-recálculo)
and an [article-by-article evidence matrix](.continue/phase-0/SCIENTIFIC-HANDBOOK.md#h-matriz-de-rastreabilidade).
Neither text has been approved or entered into force. A normative US English
edition and a final Brazilian Portuguese translation would follow approval.

## Related projects

[LEB (LLM Engineering Benchmark)](https://github.com/samirhvbr/ai-benchmark/blob/863f7b9831eedb26c41c5b3843065b6b27423942/README.md)
defines tasks and scoring for maintaining legacy software while preserving
compatibility. [SHVIA-BENCH](https://github.com/samirhvbr/shvia-bench/blob/b3f1b511b6e3ce9c6a61e13a36af3d56ed7371a4/README.md)
provides the isolated evaluation environment and instrumentation. Each project
retains its own scope, versions and history.

The team plans to publish official studies, large datasets and VM images on
[shvia.org](https://shvia.org). GitHub holds documentation, references,
manifests as they become available and revision history. Future private
bring-your-own-key (BYOK) evaluations have a separate origin and remain
outside the official ranking.

## Repository maintenance

Read the [queue](.continue/README.md), [documentation index](docs/README.md)
and [runbook](docs/runbook.md). There is no application to install. The
[changelog](CHANGELOG.md) records each publication. The [repodocs map](docs/repodocs.md)
identifies the source of the maintenance files. Report sensitive issues
[privately](SECURITY.md). See [LICENSE](LICENSE) and [NOTICE](NOTICE).
