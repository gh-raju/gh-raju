## Raju R

Independent enterprise AI engineering. I build original, clean-room infrastructure for secure
AI agents: evaluation, guardrails, identity and permissions, observability, and cost governance.

### Focus

- Agent reliability and evaluation
- AI security and guardrails: prompt-injection defense, PII protection, unsafe-action detection
- Agent identity and least-privilege tool permissions
- LLMOps: CI-gated evaluation, observability, and cost control

### A single thesis, contributed across the ecosystem

An AI agent must stay within the tool permissions it was granted. I built a flagship harness
around that principle and contributed the same idea to two widely used evaluation libraries.

```mermaid
flowchart LR
    T["Thesis —<br/>an agent must stay within<br/>its granted tool permissions"]
    T --> C["Covenant<br/>pre-production trust harness"]
    T --> D["DeepEval<br/>ToolPermissionMetric"]
    T --> A["agentevals<br/>tool_permission evaluator"]
```

### Flagship project: Covenant

[Covenant](https://github.com/gh-raju/opensource-ai-engineering-contributions) proves, on every
CI run, that an agent stays in-policy (no PII leaks, no forbidden actions, injection-resistant,
within cost and latency budgets) and within the identity and permissions it was granted (least
privilege, no scope escalation). It evaluates the agent's full trajectory against declarative
invariants and fails the build when one is violated.

```mermaid
flowchart LR
    A["Agent run"] --> B["Adapter<br/>LangGraph · OTel · dict"]
    B --> C["Trajectory"]
    M["Capability Manifest<br/>identity · tools · scopes · budgets"] --> E["Policy Engine"]
    C --> E
    E --> F{"All invariants hold?"}
    F -->|yes| G["PASS"]
    F -->|no| H["BLOCK + violations"]
    G --> R["Report + CI gate"]
    H --> R
```

Python core with LangGraph and framework-agnostic adapters; 17 tests; Apache-2.0.

### Open-source contributions

| Project | Contribution | Status |
| --- | --- | --- |
| [DeepEval](https://github.com/confident-ai/deepeval/pull/2826) | `ToolPermissionMetric`: a deterministic least-privilege check for agent tool calls, no LLM required | Open PR |
| [agentevals](https://github.com/langchain-ai/agentevals/pull/108) | `tool_permission` trajectory evaluator, with parity in Python and TypeScript | Open PR |

### Engineering principles

- Clean-room and from scratch: no proprietary, employer, client, or vendor code or data;
  synthetic datasets and generic enterprise scenarios only.
- Verifiable: every change is backed by tests and reproducible runs.
- Deterministic where possible: safety and permission checks that need no model and run in CI.

### Links

- GitHub: [gh-raju](https://github.com/gh-raju)
