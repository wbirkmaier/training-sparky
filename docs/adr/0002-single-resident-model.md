# ADR 0002 — One resident model at a time

Status: Accepted. Date: 2026-12-25 (distilled from operating evidence).

Context: Dual residency (two models, 4 GiB KV each) left 26.45 GiB at
readiness and showed swap I/O. Unified memory is shared CPU/GPU memory, not
dedicated VRAM; 128 GiB is not spare capacity.

Decision: The model manager loads a missing model and serves one resident
model at a time, preserving at least 16 GiB system headroom. Switching is
automatic but slow on first use.

Consequences: Predictable memory behaviour; switching cost is real and is
included in batch-clock benchmark results. Dual-residency experiments stay
experimental.
