# Sequence: one request, end to end

```mermaid
sequenceDiagram
    participant Dev as Developer / OpenCode
    participant Relay as Loopback relay
    participant Helper as Host helper (SSH)
    participant Mgr as Model manager
    participant VLLM as vLLM
    Dev->>Relay: chat completion request (Bearer token)
    Relay->>Helper: fixed helper invocation
    Helper->>Mgr: load model if absent
    Mgr->>VLLM: start server, readiness check
    VLLM-->>Dev: streamed reply
```

Key properties: the relay invokes a fixed helper only (no arbitrary
commands), strict host-key checking is on, and no raw model port is
reachable from any network.
