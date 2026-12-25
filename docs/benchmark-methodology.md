# Benchmark methodology

Status: Implemented and verified as the method used; raw result files are
host-local and not redistributed.

## Harnesses

- **Throughput:** exact-token prompts via tokenize/detokenize endpoints;
  streaming decode and time-to-first-token (TTFT); matrix over context
  lengths and concurrency 1/2/4/8; default 2 warmups, 5 repeats.
- **Assessment:** schema, parallel/sequential tool, and reasoning probes at
  temperature 0, 3 repeats per batch level, with a memory headroom guard.
- **Quality:** 12 Python 3.12 small-function cases, hidden tests in the
  disposable networkless Docker container, seed 42, temperature 0, one
  generation each; budgets 3072 or 8192 tokens.
- **Delivery pilots:** six two-module problems repeated twice per
  configuration, order reversed between rounds. Batch clock includes
  switching, repairs, review, tests, and returning to the default engine.
  Acceptance requires review and recheck, not just a first test pass.
  Accepted/hour = accepted x 3600 / total seconds.

## Rules

- Tokens/sec is decode speed. End-to-end task time is a different measure;
  never substitute one for the other.
- Warm repeated-prefix numbers are biased by prefix reuse and do not prove
  OpenCode performance.
- Small samples (12 cases, 6 problems) carry no confidence intervals.
  Report them as samples, not rankings with authority.
- Startup-state sensitivity was observed: early single-stream values were
  superseded by fresh-engine reversed rounds. Always note engine state.
