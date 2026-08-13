# Example: Existing Codebase Audit

## Prompt

```text
Use $what-are-the-bottlenecks in audit mode on this repository.

Goal: support 500 concurrent users while keeping p95 API latency below 400 ms
and allowing a four-person team to release safely every week.

Inspect the real code, configuration, tests, database access, deployment path,
and available runtime evidence. Rank no more than five constraints. Separate static
scale-breakers from measured runtime bottlenecks. For each top candidate, give the
cheapest decisive test and predict the next constraint after it is relieved.
```

## Expected behavior

The agent should:

1. State the inspected boundary and identify missing production evidence.
2. Trace at least one critical request path and the release/recovery path.
3. Inspect shared resources, serial stages, database access patterns, queues, retries, state growth, external providers, tests, and observability.
4. Avoid treating large files, TODO counts, missing tests, high CPU, or technical debt as self-proving bottlenecks.
5. Use runtime traces, profiles, query logs, latency percentiles, saturation, or controlled load evidence when available.
6. Classify code-only findings as possible or emerging constraints until measurement confirms present saturation.

## Illustrative result fragment

```text
Primary constraint: database connection-pool saturation on the checkout path
(medium confidence). Requests fan out into several serial queries, the pool is capped
below target concurrency, and timeout retries amplify load. Production pool wait time
is not currently recorded, so the diagnosis remains provisional.

Decisive test: record pool acquisition wait, active connections, query count, and p95
latency during a controlled 500-user workload. Promote the hypothesis if pool wait is
above 20% of request latency or the pool remains above 85% utilization during the
failure window.

Likely next constraint: the payment provider's concurrency quota or the serial inventory
reservation lock. Watch provider throttles and lock-wait percentiles after relieving the pool.
```

The exact conclusion must come from the repository and evidence. The fragment demonstrates the level of specificity, uncertainty, and decision rules expected.
