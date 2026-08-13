# Example: Early Telegram Bot Idea

## Prompt

```text
Use $what-are-the-bottlenecks in scan mode.

I want to build a Telegram personal-assistant bot. It remembers every conversation,
accepts voice messages and files, calls an LLM and web search, and can remind users
about tasks. I have not launched it yet. Audit the idea and tell me what I am most
likely overlooking.
```

## Good response shape

The answer should define the immediate goal as validating repeated user value, not surviving hypothetical million-user traffic.

Likely ranking:

1. **Current constraint — unvalidated repeat use.** The project has no behavioral evidence that users repeatedly delegate a valuable job to the bot.
2. **Emerging constraint — unbounded conversation and media state.** Retaining every interaction creates storage, context-window, retrieval, privacy, backup, and deletion obligations.
3. **Emerging constraint — cost and latency per successful outcome.** Voice transcription, search, and multi-step model calls may compound before a useful answer is delivered.

The storage issue should not be dismissed. It should be connected to explicit measurements:

- bytes, media size, and tokens per active user-day;
- retention horizon and deletion policy;
- p50/p95 retrieval/context size;
- backup and restore time;
- cost per successfully completed user job.

The cheapest decisive product experiment is a small concierge prototype with a defined repeat-use threshold. A database redesign is premature until the data-growth model shows that storage is the current limiting constraint.

## Failure modes to avoid

- Recommending Kubernetes, microservices, sharding, or a vector database before measuring demand or state growth.
- Calling all security, product, storage, and performance concerns “critical.”
- Assuming traffic, token usage, conversion, or willingness to pay without evidence.
