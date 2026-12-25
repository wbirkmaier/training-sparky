# Recorded results

Transcribed from the lab's recorded acceptance notes (Dec 2026). Raw result
files live host-locally and are not redistributed. Method:
[docs/benchmark-methodology.md](../docs/benchmark-methodology.md).
Tokens/sec and end-to-end task time are different measures; both appear
below, labelled.

## Matched typed-delivery pilots (2026-12-24)

Six two-module Python tasks, each repeated twice per configuration.
Batch clock includes switching, failures, and returning to the default.

| Builder / reviewer | First test pass | Repairs | Accepted | Wall seconds | Accepted/hour |
|---|---:|---:|---:|---:|---:|
| Qwen-family MoE / Glimmer | 10/12 | 2 | 10/12 | 1033.94 | 34.82 |
| Glimmer / fresh Glimmer | 3/12 | 9 | 11/12 | 970.80 | 40.79 |
| Glimmer / Glimmer with synthetic plan | 1/12 | 11 | 12/12 | 944.65 | 45.73 |

All 33 accepted file maps passed a second offline Docker audit.
Hybrid used local synthetic plans only; no live cloud request or
measurement. Small sample; prefer the heterogeneous team for first-pass
correctness and the local team for batch throughput *on this sample*.

## Precision decision: NVFP4 vs FP8, fresh engines (2026-12-23)

4,127-token input, Qwen-family MoE, MTP3.

| Metric | NVFP4 | FP8 |
|---|---:|---:|
| Single-stream decode | 72.47 tok/s | 76.83 tok/s |
| Median first token | 394 ms | 457 ms |
| Four-client aggregate | 114.01 tok/s | 104.33 tok/s |
| Minimum available memory | 50.43 GiB | 36.80 GiB |

## Executable coding comparison (12 cases, seed 42, temperature 0)

| Profile | Output cap | Passed | Truncated |
|---|---:|---:|---:|
| FAST MTP2 (former default) | 3072 | 8/12 | 2 |
| FAST MTP3 | 3072 | 10/12 | 2 |
| Glimmer DFlash2 | 3072 | 6/12 | 6 |
| FAST MTP3 | 8192 | 10/12 | 1 |
| Glimmer DFlash2 | 8192 | 12/12 | 0 |

One-shot, not repository-agent scores. Glimmer recovered every truncated
case at 8192; Qwen-family MoE exhausted the budget on one case.

## Soak

FAST MTP3, two clients: 1,400 successes over 1,852.8 seconds, no errors,
per-client median 63.39 tok/s, TTFT p50/p95 509/576 ms, minimum 48.59 GiB
available, peak 64 C sampled.

## Experiments (not defaults)

- TensorRT-LLM 1.4.0rc8 served the checkpoint but lost the raw-completion
  comparison to vLLM FAST (e.g. 72.47 vs 87.58 tok/s on a repeated prefix).
- SGLang ARM64 nightly served without speculation at about 33 tok/s;
  smoke test only, no ranking.
- Dual residency left 26.45 GiB at readiness with swap I/O observed.
- Warm repeated-prefix decode is biased by prefix reuse; do not use it as
  an OpenCode performance claim.
