# Changelog

All notable changes to this protocol are documented here.

The format is based on [Keep a Changelog](https://keepachangelog.com/en/1.1.0/).

## [1.0.0] — 2026-05-24

First tagged release.

The protocol has been used in production for ~4 months prior to this tag. This release marks the point at which the spec stabilized enough to be versioned and consumed by downstream tools.

### Included
- 10 cognitive passes with prescribed adversarial dimensions.
- Severity tiers (CRITICAL / HIGH / MEDIUM / LOW) with explicit ambiguity rule.
- Loop-until-clean enforcement: re-run all 10 passes after every fix round.
- Hub verification sub-check for Pass 7 (regression).
- Dispatch path verification sub-checks for Pass 10 (integration).
- Override clause: pattern-based rejection of premature ship attempts.
- Comparison table against existing AI code review tools (CodeRabbit, Qodo, Cursor Bugbot, Anthropic Code Review, SonarQube).
- Honest limitations section (model dependency, no formal proof, context degradation, false positive rate, override adherence).

### Repository hygiene
- MIT license.
- `CONTRIBUTING.md`, `CODE_OF_CONDUCT.md`, `SECURITY.md`.
- Issue templates: bug report, pattern proposal, failure mode report.
- Discussions enabled.

[1.0.0]: https://github.com/hlbrt-consulting/10-pass-protocol/releases/tag/v1.0.0
