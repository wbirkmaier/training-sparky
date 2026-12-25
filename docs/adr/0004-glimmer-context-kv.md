# ADR 0004 — Glimmer 64K context and 16 GiB KV fix

Status: Accepted. Date: 2026-12-24.

Context: Glimmer compaction stalls were traced to a client/server 32K
context cap: the server accepted and then truncated, and compaction could
not complete. Qwen4 and Nemotron share the same structural 32K cap.

Decision: Raise Glimmer server-side to 64K context with 16 GiB KV; provider
client ceiling is 48K context + 8K output. Leave Qwen4 and Nemotron unchanged, per owner
decision.

Consequences: Glimmer compaction completes. The same bug class remains open
for Qwen4 and Nemotron; their 32K behaviour is a known limitation, not an
oversight.
