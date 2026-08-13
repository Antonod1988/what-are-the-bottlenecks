# Example: CI and Release Bottleneck Gate

This pattern uses the skill as an analysis step in CI. The agent receives read-only artifacts and produces a report; it does not mutate production or run unapproved load tests.

## Prompt template

```text
Use $what-are-the-bottlenecks in audit mode.

Goal: determine whether this release introduces a new constraint or materially worsens
the current one for the stated service objective.

Inputs:
- architecture or service map: {{architecture_artifact}}
- changed files and diff: {{diff_artifact}}
- test and build timings: {{ci_timing_artifact}}
- benchmark or load-test summary: {{benchmark_artifact}}
- dependency and quota changes: {{dependency_artifact}}
- known incident and rollback history: {{incident_artifact}}

Required output:
1. Primary current constraint and confidence.
2. Any new emerging constraint introduced by this release.
3. Evidence for and against each finding.
4. A decisive follow-up test with a threshold.
5. Likely next constraint after relief.
6. Inspected and missing evidence.

Do not fail the release merely because a risk exists. Recommend a block only when the
evidence shows an unacceptable constraint against an explicit release objective or budget.
```

## Suggested machine-readable companion

If the CI agent supports structured output, request a small JSON summary in addition to the Markdown report:

```json
{
  "verdict": "pass | investigate | block",
  "primary_constraint": "string",
  "classification": "current constraint | emerging constraint | risk | symptom | unknown",
  "confidence": "low | medium | high",
  "release_impact": "none | improves | worsens | unknown",
  "decision_rule": "string",
  "missing_evidence": ["string"]
}
```

Keep the decision rule tied to a real service, cost, safety, compliance, or delivery objective. Avoid generic score thresholds with no operational meaning.
