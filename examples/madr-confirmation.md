# Keep queue-level evidence for routing releases

## Context and Problem Statement

A pooled result can hide a regression in the smaller queue. The on-call maintainer needs to be able to reproduce the release decision from saved predictions.

## Considered Options

- Accept a release on the pooled score.
- Require each queue to pass on the same revision.

## Decision Outcome

Require each queue to pass. This adds a check per queue and preserves evidence of regressions that a pooled result could hide.

### Confirmation

Use the same reviewed tickets for all candidates. For each queue, record the sample, required threshold, observed score and revision. Accept a revision only when all required queues pass together. Keep the failed result when recording a rerun.

A [recurring CI audit record](https://github.com/loopdose/recurring-ci-issue-template/blob/08f4db4567602788a2229a9143f6722a165b052f/.github/ISSUE_TEMPLATE/recurring-ci-check.md) provides fields for the comparison and rerun. Its [MIT notice](https://github.com/loopdose/recurring-ci-issue-template/blob/08f4db4567602788a2229a9143f6722a165b052f/LICENSE) accompanies copies.

Format reference: [Markdown Architectural Decision Records](https://github.com/adr/madr/blob/0aeec91ad7d208ecc1e8244b4d8b73ee11aeb26d/template/adr-template.md).
