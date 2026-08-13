# Diagnostic lenses

Use this catalog to avoid blind spots after framing the goal and critical flow. Select the lenses that can plausibly constrain the current scenario; do not turn them into a generic checklist report.

## Contents

1. Universal flow signals
2. Idea and product
3. Delivery and organization
4. Software and architecture
5. Data and storage
6. AI and agent systems
7. Infrastructure and operations
8. Security, safety, and compliance
9. Economics and dependencies
10. Scale transitions

## 1. Universal flow signals

Look for:

- accumulating work, inventory, messages, requests, users, errors, or decisions;
- high utilization and low headroom at a shared resource;
- long or highly variable wait time compared with service time;
- serial stages and fan-in points;
- rework loops, retry storms, coordination cycles, and delayed feedback;
- contradictory sensors, missing fields, ambiguous labels, sampling gaps, and metrics that cannot distinguish competing causes;
- one-way doors, scarce expertise, manual approvals, or single owners;
- unbounded inputs meeting bounded processing or storage;
- local optimization that starves or floods adjacent stages;
- a hard external limit: law, quota, physics, platform policy, contract, budget, or deadline.

Queues are evidence of mismatch, not automatically the root cause. Trace upstream admission and downstream capacity.

## 2. Idea and product

- Problem strength: Is the pain frequent, costly, urgent, and owned by a reachable actor?
- Adoption: Is behavior change, trust, installation, onboarding, or switching cost the limiting step?
- Distribution: Can the product acquire users at a sustainable cost, or is the build easier than reaching demand?
- Value delivery: What exact event delivers value, and what prevents users reaching it?
- Retention: Does value repeat, or is the idea a one-time novelty?
- Marketplace cold start: Which side must arrive first, and how is initial liquidity created?
- Support burden: Does usage create manual work faster than revenue or automation capacity?
- Misaligned incentives: Does the payer differ from the user or beneficiary?
- Timing: Does the product depend on regulation, ecosystem maturity, or a platform capability not yet available?
- Validation debt: Which core belief has no behavioral evidence yet?

For an idea-only input, prefer falsifiable pre-build tests over speculative architecture work.

## 3. Delivery and organization

- Work in progress, review queues, approvals, handoffs, and release cadence.
- Bus factor, scarce specialists, ambiguous ownership, and decision latency.
- Environment or test flakiness that blocks feedback.
- Dependency ordering and a critical path dominated by one unresolved decision.
- Requirements churn, unclear acceptance, or feedback arriving after implementation.
- Manual operations, migrations, content, moderation, sales, or customer-success work.
- Coordination cost growing faster than team capacity.
- Incentives that reward local output rather than end-to-end outcomes.

Git activity is a proxy, not proof of delivery capacity. Inspect cycle time and blocked work when available.

## 4. Software and architecture

- Critical request, event, batch, startup, build, deploy, and recovery paths.
- Shared mutable state, global locks, serialization points, contention, and sync I/O.
- N+1 work, repeated parsing/serialization, chatty networks, and fan-out amplification.
- Unbounded loops, collections, caches, retries, logs, payloads, or recursion.
- Coupling that makes the rate of safe change the actual constraint.
- Missing seams around volatile dependencies or business rules.
- Failure domains, single points of failure, cascading timeout/retry behavior.
- Algorithms or data structures whose complexity crosses the target-scale budget.
- Test topology: slow or flaky critical suites, missing end-to-end proof, weak observability.
- Build/deploy friction, platform-specific behavior, rollback cost, and configuration drift.

Static code establishes mechanisms and possible scale-breakers. It rarely proves a runtime bottleneck without measurement.

## 5. Data and storage

- Growth rate versus capacity, retention, deletion, archival, backup, and restore time.
- Access-pattern mismatch, hot partitions, missing indexes, scans, write amplification.
- Schema evolution, migration duration, compatibility windows, and lock risk.
- Consistency, ordering, duplication, idempotency, and reconciliation work.
- Data quality, provenance, freshness, labeling, permissions, and leakage.
- Large conversation histories, media, telemetry, embeddings, audit logs, and generated artifacts.
- Memory/disk pressure, transfer and egress, serialization format, and compression.
- Recovery objectives: can state actually be restored within the required time?

For the user's bot example, quantify per-user/per-message state growth, retention horizon, retrieval pattern, provider context limits, backup needs, and deletion obligations before selecting a database.

## 6. AI and agent systems

- Model capability at the hardest required decision, not average demo quality.
- Context growth, retrieval recall, stale memory, compaction loss, and prompt-cache behavior.
- Tool discoverability, schema ambiguity, environment drift, and unavailable capabilities.
- Latency multiplication across sequential model/tool calls.
- Token, inference, browsing, image, or provider cost per successful outcome.
- Rate limits, concurrency, provider outage, model drift, and vendor lock-in.
- Evaluation coverage, nondeterminism, hallucination, and weak completion signals.
- Human approval or review throughput.
- Permissions, prompt injection, data exfiltration, and side-effect containment.
- Retry loops and autonomous work that consumes budget without increasing success probability.
- State durability across turns, processes, agents, and context resets.

Measure success per completed user outcome, not model-call success. An agent can be fast and cheap per call while expensive and unreliable per task.

## 7. Infrastructure and operations

- CPU, memory, disk, network, connection pools, thread pools, file descriptors, and quotas.
- Capacity at peak and burst, not only averages.
- Cold starts, startup ordering, health checks, autoscaling lag, and backpressure.
- Regional/provider dependencies, availability zones, DNS, certificates, and secrets rotation.
- Observability gaps that extend detection or recovery time.
- Incident response, rollback, backup restore, disaster recovery, and operator load.
- Cost cliffs and billing granularity.
- Resource leak or saturation slopes, not just snapshots.

Prefer traces, profiles, queue depth, utilization, percentiles, error budgets, and controlled load evidence. Obtain authorization before load-testing shared or production systems.

## 8. Security, safety, and compliance

- A mandatory control that blocks launch, customer procurement, or data access.
- Privilege concentration, secrets, tenant isolation, and irreversible actions.
- Abuse, fraud, spam, moderation, and adversarial input volume.
- Privacy, retention, deletion, residency, auditability, and consent.
- Licensing, intellectual property, export, accessibility, or sector regulation.
- Safety review or human oversight capacity.

Security flaws are important but only bottlenecks when they constrain the stated outcome or create an unacceptable existential precondition. Preserve them as risks otherwise.

## 9. Economics and dependencies

- Gross margin and cost per successful outcome at target usage.
- Variable cost growing faster than value or revenue.
- Cash, runway, procurement lead time, or minimum contract commitment.
- Third-party quota, terms, roadmap, price, availability, deprecation, or account access.
- A supplier, app store, social platform, API, payment rail, or key customer as a single gate.
- Replacement and exit cost.
- Hardware availability, shipping, staffing market, or physical throughput.

When provider facts may have changed, verify them from current primary sources if web access is available; otherwise label them unverified.

## 10. Scale transitions

Evaluate at explicit breakpoints rather than saying "at scale":

- prototype -> first real user;
- one user -> concurrent users;
- internal -> public/adversarial;
- hundreds -> thousands -> millions of records or events;
- one operator -> handoff/team operation;
- free/demo -> paid and supportable;
- single tenant -> multi-tenant;
- one region/provider -> resilience requirement;
- manual recovery -> defined service level.

For each likely transition, ask what resource, assumption, interface, or human process saturates first and what leading indicator reveals it.
