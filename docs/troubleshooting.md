# Troubleshooting

Failure modes actually observed in this lab.

## Context-overflow / compaction stall

Symptom: an agent stalls during compaction. Likely cause: the server
context cap is lower than the client assumes. Fix verified for Glimmer:
64K server-side, 16 GiB KV, 48K context + 8K output client ceiling (ADR 0004). Qwen4 and
Nemotron still have the 32K structural cap.

## First use after a model switch is slow

Expected. The helper loads a missing model before streaming. Cold start
can take minutes. Do not start a second lifecycle manager or restart a
busy server to "fix" it.

## Worker times out reading a file

Native OpenCode tool reads have been intermittent on some models. Treat a
timeout as an unconfirmed state: verify the file before retrying, and do
not assume the worker acted.

## Memory pressure / swap

Two resident models, or a KV cache sized for a long context while other
work runs, can push unified memory into swap. Keep at least 16 GiB
headroom; prefer one resident model (ADR 0002).

## Startup-state-sensitive throughput

Measurements taken immediately after engine start do not match fresh,
settled runs. Re-measure with warmups and, for decisions, reversed rounds.

## Model blocked by size

A checkpoint whose weight index exceeds physical memory must not be loaded
unsafely. Record it as blocked, not failed.
