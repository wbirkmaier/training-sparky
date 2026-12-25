# ADR 0001 — Qwen-family MoE FAST MTP3 as the production default

Status: Accepted. Date: 2026-12-23 (recorded decision; adopted in this repo
2026-12-25). Supersedes: earlier MTP2 baseline.

Context: Fresh-engine comparisons on a 4,127-token input showed NVFP4
single-stream decode 72.47 tok/s vs FP8 76.83 tok/s, median first token
394 ms vs 457 ms, four-client aggregate 114.01 vs 104.33 tok/s, and minimum
available memory 50.43 GiB vs 36.80 GiB. FP8 scored one more pass on a
12-task coding sample (11/12 vs 10/12) but consumed far more memory.

Decision: Keep vLLM FAST MTP3 with NVIDIA NVFP4 weights, 4 GiB FP8 KV cache,
32,768 context, four sequences. FP8 weights and TensorRT-LLM remain
experiments, not defaults.

Consequences: Safer memory headroom on unified memory; slightly slower fresh
single-stream decode. The 100 tok/s single-stream objective remains open;
warm repeated-prefix numbers do not establish it in OpenCode.
