# ADR 0005 — Disposable execution for generated code

Status: Accepted. Date: 2026-12-25 (distilled from security helpers).

Context: Generated drafts must be tested without trusting model output.
Host execution of model-generated code is not acceptable.

Decision: Test generated code only in a disposable container: exact image
already present (`--pull=never`), no network, read-only root filesystem,
unprivileged UID/GID 65534, dropped capabilities, `no-new-privileges`,
256 MiB memory, one CPU, 64 processes, `noexec,nosuid` tmpfs at `/tmp`, no
host mounts or host environment. Synthetic data only.

Consequences: Drafts can be behaviour-tested and audited offline. This is
an opt-in local safeguard, not a security certification.
