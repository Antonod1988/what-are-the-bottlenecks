# Example: AI-Agent Workflow Audit

## Prompt

```text
Use $what-are-the-bottlenecks in deep mode.

Audit this coding-agent workflow from user request to verified pull request. Include
planning, context assembly, model calls, tool discovery, repository edits, tests,
human approvals, CI, and review. The goal is to increase verified tasks per day without
raising escaped-defect rate or model spend per accepted task.

Use traces and evaluation results when available. Identify the primary current constraint,
the first likely constraint at 2x throughput, and one experiment that can disprove each.
```

## Relevant lenses

- Success per accepted task rather than success per model call
- Sequential model/tool latency multiplication
- Context growth, stale memory, and compaction loss
- Tool discovery and schema ambiguity
- Retry loops that consume budget without increasing success probability
- Test and CI queue time
- Human approval and review capacity
- Incomplete or weak completion signals
- Provider rate limits and model drift
- Permission gates and external side effects

## Illustrative causal chains

These are hypotheses, not canned answers:

```text
large ambiguous tasks
-> long planning and context assembly
-> repeated tool/model loops
-> high latency and spend
-> fewer verified tasks per day
```

```text
weak automated acceptance
-> human reviewers re-run tests and inspect broad diffs
-> review queue accumulates
-> completed code waits for approval
-> throughput stops increasing despite more agents
```

The audit should determine which chain is actually rate-limiting. If review is the primary constraint, adding more coding agents may make the system worse by increasing work in progress.

## Useful measurements

- end-to-end time per accepted task;
- model/tool calls and cost per accepted task;
- time waiting for model, tools, tests, CI, and human review;
- rework and retry count;
- first-pass acceptance and escaped-defect rate;
- queue depth at each handoff;
- context size and compaction events;
- failure rate by tool, model, and task class.
