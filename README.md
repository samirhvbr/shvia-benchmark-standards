# SHVIA Benchmark

> **Status:** `PROPOSED` · Scientific governance under development.

This repository develops common rules for evaluating software quality and
defensive engineering. The goal is to let readers trace a claim to its evidence
and recalculate official results offline without private systems, API calls
or model tokens.

## Current proposals

**The revised pair is ready for a new independent audit.** The
[consolidation record](docs/phase-0-4.md) explains the five responses,
including how to score an item with no defensible answer key. The
[first audit](docs/phase-0-5-a.md) applies only to the earlier pair.
The [phase 0 queue](.continue/README.md) tracks the next audit and the
evidence needed for human deliberation. The [original review package](docs/phase-0-1.md)
remains available.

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
