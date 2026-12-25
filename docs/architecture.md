# Architecture

Status: Implemented and verified for the runtime as described; the future
LAN API in section 4 is Proposed.

## 1. Context view

One home-lab host (DGX Spark, GB10, ARM64, 128 GiB unified memory) serves
inference. One workstation runs OpenCode and a loopback relay. No inference
port is exposed on any network interface. The relay authenticates with a
Bearer token held only in memory, invokes a fixed helper over SSH, and the
helper loads a missing model before streaming the reply. Model switching is
automatic with normally one resident model; first use after a switch can
take several minutes.

## 2. Container / component view

```mermaid
flowchart TD
    subgraph workstation[Workstation]
        oc[OpenCode + agent teams]
        relay[Relay LaunchAgent<br/>loopback only]
    end
    subgraph host[DGX Spark host]
        mgr[Model manager CLI<br/>headroom + drain guards]
        vllm[vLLM, OpenAI-compatible]
        mem[(Unified memory<br/>at least 16 GiB headroom preserved)]
    end
    oc --> relay -->|SSH, strict host-key checking| mgr
    mgr --> vllm --> mem
```

## 3. Agent teams

| Team | Model | Worker power | Cloud transport |
|---|---|---|---|
| SupervisorGlimmer | Glimmer | Real local execution (edits, commands) | None |
| SupervisorSpark0 | Qwen-family MoE | Proposal-only | None |
| SupervisorHybrid | Glimmer | Proposal-only | None — Astra handoffs are proposed only, exact-payload approval required |

Providers also include local Ollama variants for comparison work. A single
custom tool exposes a reviewed, deterministic draft/test/review bundle path;
generated code runs only in a disposable restricted environment.

## 4. Proposed: LAN inference API

A parked design replaces the relay + per-prompt SSH with one private LAN
API owning start/stop/readiness by model name. Not started. Gated checklist,
port-plan resolution, TLS/API-key auth, and loopback staging are required
first. See [ROADMAP.md](../ROADMAP.md).

## 5. What is not here

No production deployment, no multi-host fleet, no cloud inference leg in
operation, no persistent memory service in production use.
