# Roadmap

Experiments only. Each entry states a hypothesis, a method, and a success
criterion. Nothing here is a result. Items are ordered by dependency, not by
promised date.

## Near term

### 1. Close the 100-run native handoff gate

- Hypothesis: native OpenCode handoffs fail intermittently because of tool
  timeouts and unconfirmed worker state, not because the task definitions
  are wrong.
- Method: run 100 typed handoffs, record timeouts, unconfirmed states, and
  acceptance per run.
- Success: 100 runs complete with every timeout classified and no silent
  assumption that a timed-out worker acted.

### 2. Apply the context/KV fix pattern to Qwen-family MoE and Nemotron

- Hypothesis: the same client/server 32K cap that stalled Glimmer exists
  for Qwen-family MoE and Nemotron and can be fixed the same way.
- Method: measure server cap vs client ceiling, raise server context with
  matching KV, re-run compaction checks.
- Success: compaction completes for all three models without memory
  pressure. Owner decision required before changing either default.

### 3. Single vs multi-agent, properly measured

- Hypothesis: a builder plus an independent reviewer accepts more work
  first-pass than a single agent, at a cost that may not be worth it.
- Method: same tasks, same engine state, batch clock including switching.
  Report acceptance and accepted/hour, not tokens/sec.
- Success: a decision with numbers, including the case where single-agent
  wins on throughput.

## Medium term

### 4. Local vs cloud for planning only

- Hypothesis: a cloud plan improves acceptance without cloud execution,
  if plans are treated as proposals requiring exact-payload approval.
- Method: matched tasks, synthetic plans first, then one approved live
  handoff with the exact payload reviewed.
- Success: acceptance improves over the local baseline and no payload is
  sent without approval. No cloud transport exists today.

### 5. Homogeneous vs heterogeneous teams

- Hypothesis: heterogeneous builder/reviewer pairs catch errors a
  homogeneous pair misses, at higher switching cost.
- Method: extend the Dec 2026 pilots with more tasks and reversed order.
- Success: a team-selection rule based on measured first-pass and
  accepted/hour, not preference.

### 6. Private LAN inference API (proposed)

- Hypothesis: one LAN API owning start/stop/readiness by model name is
  simpler and safer than per-request SSH from a relay.
- Method: resolve the port plan, stage loopback-only, then add TLS and
  API-key auth before any LAN exposure.
- Success: loopback staging passes, then LAN acceptance gates pass before
  any exposure. Not started.

### 7. Reliability and recovery drills

- Hypothesis: documented recovery (restart, model switch, memory
  pressure) can be made boring and repeatable.
- Method: scripted drills for cold start, switch under load, and KV
  pressure; record recovery time and state checks.
- Success: each drill has a recorded result and a written runbook entry.

### 8. Quality gates and human-in-the-loop

- Hypothesis: explicit human gates at acceptance, not at every step,
  preserve speed without losing the review benefit.
- Method: compare gate placement across pilots; record where humans
  actually intervened.
- Success: gate placement justified by intervention data.

### 9. Compute and token economics

- Hypothesis: accepted/hour is the right unit for team choice; tokens/sec
  misleads.
- Method: record tokens, wall time, and accepted count per batch.
- Success: a published cost-per-accepted-task comparison across teams.

### 10. Persistent memory, carefully

- Hypothesis: durable project memory reduces repeated discovery without
  leaking private data into shared artifacts.
- Method: keep memory local and sanitized; test retrieval on real tasks.
- Success: measured reduction in rework, with a sanitization review
  before any sharing.

## Later

### 11. OpsOEK (proposed application)

OpsOEK is a proposed application for operations knowledge. It is not
implemented in this repo. Any future work starts from a fresh evidence
review, not from assumptions in this roadmap.

### 12. Secure MCP

- Hypothesis: MCP servers can be added without widening worker trust.
- Method: one server at a time, permission-scoped, with an independent
  review of what the server can reach.
- Success: a threat-model entry per server, implemented vs proposed
  clearly separated.
