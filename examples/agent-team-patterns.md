# Agent team patterns (example)

Status: Implemented and verified as permission design; performance
comparisons are small-sample pilots (see benchmarks/results.md).

| Pattern | Builder | Reviewer | Execution power | Use when |
|---|---|---|---|---|
| Heterogeneous | Qwen-family MoE | Glimmer | Local (Glimmer team) | First-pass correctness matters |
| Homogeneous, separate review | Glimmer | Fresh Glimmer context | Local | Local batch throughput matters |
| Plan-guided | Glimmer | Glimmer + synthetic plan | Proposal-only workers | No execution should happen yet |

Management-as-code notes:

- Permission boundaries are configuration, reviewed like code.
- A stronger test score never grants a model more privileges.
- Escalation is explicit: proposal-only teams hand work to a human or an
  execution-capable team; they do not improvise execution.
- Cost and token use are recorded per batch (see delivery results), so
  team choice is an economics decision, not a preference.
