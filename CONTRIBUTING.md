# Contributing

Contributions are welcome, especially corrections to measurements and
clarifications to the decision records.

## Ground rules

- Evidence first. A claim needs a recorded source: a benchmark run, a
  configuration, or an observed failure. Do not add results that were
  not measured.
- Keep the status labels honest: Implemented and verified, Implemented
  but not fully validated, Experimental, Proposed, Deprecated or
  abandoned.
- Sanitized only. No secrets, private hostnames or IPs, personal data,
  private repository references, raw transcripts, or third-party model
  weights.
- Architecture changes need an ADR in `docs/adr/` explaining why, and
  the affected diagrams updated in the same change.
- Benchmark changes need the methodology in
  `docs/benchmark-methodology.md` updated too. Tokens/sec and end-to-end
  task time are different measures.

## Process

1. Open an issue describing the evidence or the gap.
2. Submit a pull request that keeps docs, diagrams, and ADRs consistent.
3. A maintainer reviews for accuracy and sanitization before merging.

## Style

Plain language, first person where the voice is personal. No em dashes.
State limits next to claims.
