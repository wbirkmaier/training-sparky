# training-sparky

> A single DGX Spark in a home lab now serves local AI coding agents through a
> workstation relay, with tested model settings, independent code review, and
> explicit permission boundaries. This repo documents what was measured, what
> was decided, and what is still only a hypothesis.

An open-source enterprise AI engineering lab exploring NVIDIA DGX Spark, local inference, secure multi-agent systems, AI reliability engineering and management as code.

## What this is

A record of building and operating a local, private inference platform for
agentic software development: pinned models served by vLLM on one ARM64 GB10
machine, reached from a workstation through an authenticated loopback relay,
driven by three supervisor agent teams with deliberately different powers.
The interesting work is not the hardware. It is the decisions around it:
which precision and speculation settings actually hold up, how much context
a coding agent needs before it stalls, when a worker may edit files and when
it may only propose, and how to prove a result instead of trusting a demo.

## Status labels used everywhere

| Label | Meaning |
|---|---|
| Implemented and verified | Tested against the running system; evidence cited |
| Implemented but not fully validated | Running, but a stated acceptance gate is still open |
| Experimental | Tried and recorded; not a production default |
| Proposed | Designed or planned; not deployed |
| Deprecated or abandoned | Superseded; kept for the history of the decision |

## Architecture

```mermaid
flowchart TD
    dev[Developer / OpenCode on workstation] --> relay[Loopback relay<br/>LaunchAgent, fixed helper over SSH]
    relay --> host[DGX Spark host<br/>GB10, 128 GiB unified memory]
    host --> mgr[Model manager<br/>single resident model, headroom guards]
    mgr --> vllm[vLLM server<br/>OpenAI-compatible API]
    vllm --> qwen[Qwen-family MoE<br/>NVFP4, MTP3, FP8 KV 4 GiB, 32K, 4 seq]
    vllm --> glimmer[Glimmer<br/>NVFP4 + DFlash2 assistant, 64K, 16 GiB KV]
    vllm --> nemo[Nemotron<br/>served, not default]
    dev --> teams[Agent teams<br/>SupervisorGlimmer / SupervisorSpark0 / SupervisorHybrid]
    teams -->|real local execution| glimmer
    teams -->|proposals only, no execution| spark0[SupervisorSpark0]
    teams -->|proposals only, no cloud transport| hybrid[SupervisorHybrid]
```

See [docs/architecture.md](docs/architecture.md) for the full view, and
[docs/diagrams/sequence.md](docs/diagrams/sequence.md) for a request workflow.

## Highlights (evidence, not claims)

- **Production default, verified:** Qwen-family MoE on vLLM, FAST MTP3,
  NVIDIA NVFP4 weights, 4 GiB FP8 KV cache, 32,768 context, four sequences
  ([ADR 0001](docs/adr/0001-inference-default.md)).
- **Reliability fix, verified:** Glimmer context-overflow stalls traced to a
  client/server 32K cap, fixed server-side to 64K with 16 GiB KV; the client
  ceiling is 48K context + 8K output ([ADR 0004](docs/adr/0004-glimmer-context-kv.md)). Qwen4 and
  Nemotron share the structural cap and were left unchanged by decision.
- **Permission design, verified by configuration:** only the Glimmer team
  executes edits and commands locally; Spark0 and Hybrid workers are
  proposal-only (`* : deny` on workers). Hybrid has no cloud transport.
- **Matched delivery pilots, Dec 2026:** six two-module tasks x2 per
  configuration. Spark (Qwen4 build / Glimmer review) 10/12 accepted,
  34.82/hour; Glimmer self-review 11/12, 40.79/hour; Hybrid with synthetic
  plans 12/12, 45.73/hour. All 33 accepted drafts passed a second offline
  Docker audit. Small sample; see [benchmarks/results.md](benchmarks/results.md).
  Single- vs multi-agent superiority is a hypothesis to test, not a conclusion.

## Contents

- [docs/architecture.md](docs/architecture.md) — runtime views and boundaries
- [docs/adr/](docs/adr/) — Architecture Decision Records
- [docs/security-threat-model.md](docs/security-threat-model.md) — implemented vs proposed controls
- [docs/benchmark-methodology.md](docs/benchmark-methodology.md) — how numbers were produced
- [docs/troubleshooting.md](docs/troubleshooting.md) — failure modes seen in practice
- [configurations/](configurations/) — sanitized example configs (no secrets)
- [benchmarks/results.md](benchmarks/results.md) — recorded results only
- [examples/](examples/) — typed delivery protocol and agent-team patterns
- [ROADMAP.md](ROADMAP.md) — experiments with hypotheses and success criteria
- [articles/linkedin/](articles/linkedin/) — draft article and feed post (not published)

## Known limitations

- Raw benchmark result files live host-locally and are not redistributed here;
  numbers are transcribed from the recorded acceptance notes.
- Samples are small (12-case quality suite; 6-problem delivery pilots) with no
  confidence intervals. Prefix-reuse biases warm-decode numbers.
- A 100-run native handoff gate is still open. Native OpenCode handoffs are
  intermittent in practice.
- The future LAN inference API is proposed, not built.

## License

Apache License 2.0 (see [LICENSE](LICENSE)). Proposed; subject to owner
approval before first publication.

## Contributing and security

See [CONTRIBUTING.md](CONTRIBUTING.md) and [SECURITY.md](SECURITY.md).
