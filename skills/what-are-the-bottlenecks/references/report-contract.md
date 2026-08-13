# Report contract

Keep the answer proportional to evidence. Use the compact contract for `scan`; use the full contract for `audit` and `deep`.

## Compact scan

### Verdict

State the likely primary constraint in one sentence, the goal it limits, and confidence.

### Why it dominates

Give the short causal chain and strongest evidence. State the most plausible competing hypothesis.

### Ranked bottlenecks

Use at most three rows:

| Rank | Candidate | Class | Horizon | Evidence | Impact | Confidence |
|---|---|---|---|---|---|---|

Allowed classes: `current constraint`, `emerging constraint`, `risk`, `symptom`, `unknown`.

### Next tests

For each leading hypothesis, give the cheapest decisive test, expected result, threshold, and how the decision changes.

### Blind spots

State assumptions, unavailable evidence, and what was not inspected.

## Full audit

### 1. Executive diagnosis

In three to six bullets:

- primary constraint for the current scenario;
- first likely constraint at the next milestone or scale;
- the most dangerous hidden assumption;
- the highest-value next experiment;
- overall confidence and why.

### 2. Goal, scenario, and boundary

State outcome, success signal, actor, current/target scale, hard constraints, selected depth, and the exact inspected scope.

### 3. Critical flow

Show a compact flow and mark the suspected constraint, queues, scarce resources, and external gates. A one-line flow is usually enough.

Example:

`user discovery -> onboarding -> request -> model/tool loop -> stored state -> answer -> retention`
`                                  ^ likely current constraint: review/tool latency`

### 4. Ranked constraint register

Use up to five rows:

| Rank | Candidate and class | Goal/flow limited | Mechanism and trigger | Evidence for / against | Impact | Confidence | Decisive test |
|---|---|---|---|---|---|---|---|

Do not assign numeric scores unless the underlying inputs are measured. Confidence labels:

- `high`: directly observed or supported by multiple independent facts;
- `medium`: mechanism and some evidence exist, but the decisive observation is missing;
- `low`: plausible inference that materially depends on an assumption.

### 5. Primary causal chain

Use:

`driver -> accumulation/saturation -> local failure -> system effect -> outcome loss`

Name upstream root causes, downstream symptoms, feedback loops, and tradeoffs. Explain why the runner-up is not primary under the current scenario.

### 6. Action sequence

Order actions as:

1. `Instrument/verify` — gather the discriminating evidence.
2. `Contain` — prevent immediate harm without large redesign.
3. `Relieve` — change capacity, demand, policy, architecture, or workflow at the validated constraint.
4. `Exploit` — ensure existing constraint capacity is used effectively before adding more.
5. `Guard` — add a budget, alert, test, owner, or review cadence.

For every action provide owner/capability, effort scale, expected outcome, threshold, and rollback or stop rule where relevant.

### 7. Constraint migration

State what likely becomes limiting after the primary constraint is relieved. Include the leading indicator to watch. This prevents a local fix from merely moving the queue.

### 8. Coverage and unknowns

Report:

- inspected sources and flows;
- excluded or inaccessible runtime, business, user, security, or operational evidence;
- assumptions that could reorder the ranking;
- confidence limit: what the audit cannot prove.

## Example: early Telegram bot idea

This example demonstrates classification, not a canned answer.

**Verdict:** For a pre-launch personal-assistant bot, the primary constraint is more likely validated repeat usage than storage capacity. Storage is an emerging constraint only if conversation/media retention is unbounded or deletion/backup requirements are ignored.

| Rank | Candidate | Class | Evidence | Confidence | Decisive test |
|---|---|---|---|---|---|
| 1 | Users do not repeat the core job | current constraint | No behavioral validation yet | medium | Concierge prototype; require a defined repeat-use rate over two weeks |
| 2 | Conversation state grows without a retention boundary | emerging constraint | Proposed persistent histories; no size model | medium | Measure bytes and tokens per active user-day, then project p50/p95 retention |
| 3 | Model/provider cost exceeds value | emerging constraint | Multi-call agent loop; no cost-per-success model | low | Log total tokens/tools per successful user outcome and compare with price or budget |

The point is not to dismiss storage. It is to place it at the correct horizon and request the measurement that can promote it to the primary constraint.

## Phrasing discipline

Prefer:

- "The strongest current constraint is X because..."
- "Y is serious but not rate-limiting under the stated scenario."
- "This is inferred from static structure; runtime saturation is unverified."
- "If assumption A changes, candidate B becomes primary."
- "Fixing X will likely expose Y next."

Avoid:

- "This definitely will not scale" without scale, load, or a mechanism.
- "Critical" for every finding.
- "Use caching/microservices/Kubernetes/AI agents" without a measured constraint.
- Long checklists that obscure the one decision the user should make next.
