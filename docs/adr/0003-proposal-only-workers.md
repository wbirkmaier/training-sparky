# ADR 0003 — Proposal-only workers for Spark0 and Hybrid teams

Status: Accepted. Date: 2026-12-25 (distilled from permission configuration).

Context: A cheaper builder/reviewer team that edits files on the workstation
is a trust decision, not a performance feature. Hybrid plans must never be
forwarded to a cloud model without exact-payload approval.

Decision: SupervisorGlimmer workers execute locally. SupervisorSpark0 and
SupervisorHybrid workers are denied all tools by permission design and may
only produce proposals. No cloud transport exists for Hybrid.

Consequences: Glimmer is the only team that can change the workstation; the
others need a human or an execution-capable team to act on their output.
This is a deliberate security boundary, not a missing feature.
