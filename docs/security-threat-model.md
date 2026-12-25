# Security and threat model

This page separates implemented controls from proposed ones. Nothing here
is a certification. The system is a single-operator home lab.

## Assets

- Workstation source code and credentials.
- The relay Bearer token (kept only in memory at runtime).
- Host model weights, archives, and inference availability.
- Generated code, which is treated as untrusted input.

## Trust boundaries

```mermaid
flowchart LR
    dev[Developer workstation] -->|loopback only| relay[Relay]
    relay -->|SSH, strict host-key checking| host[DGX Spark host]
    host --> vllm[vLLM loopback ports]
    draft[Model-generated code] -->|untrusted| sandbox[Disposable container]
```

## Implemented and verified

- No inference port exposed on any network interface; loopback relay only.
- Bearer authentication on the relay; token read at runtime, never printed
  or placed in command-line arguments.
- Proposal-only workers for Spark0/Hybrid by permission design (ADR 0003).
- Disposable, networkless container execution for generated code (ADR 0005).
- Model manager headroom and drain guards; single resident model (ADR 0002).
- Opt-in staging gateway tested locally for one delegation; no production
  LAN exposure.

## Proposed (not deployed)

- Private LAN inference API with TLS and API-key auth (see ROADMAP).
- Enforced inference isolation and LAN gateway acceptance gates.
- Cloud handoff transport with exact-payload approval (no transport exists).
- Network segmentation / VLAN design for the lab.

## Residual risks

- Native OpenCode handoffs are intermittent; a worker that times out can
  leave a task in an unclear state.
- Compaction resilience for Qwen4/Nemotron is prompt-level only; there is
  no global compaction configuration.
- Single-operator system: no segregation of duties, no audit service.
