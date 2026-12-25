# Security policy

This is a single-operator home-lab portfolio repo. It documents a local
system; it is not a hardened production service and it makes no
compliance or certification claim.

## What is in this repo

Sanitized examples only. No secrets, no private hostnames or IP
addresses, no private repository references, no model weights, and no
raw transcripts. Configuration examples use placeholders and omit any
credential field by design.

## Reporting

If you find a security issue in material published here, open a private
report through GitHub Security Advisories on this repository, or contact
the maintainer through the repository profile. Do not post credentials
or exploit details publicly.

## Handling secrets

- Never commit API keys, SSH keys, tokens, or passwords. Read them at
  runtime from a secret store or the OS keychain.
- Never pass secrets as command-line arguments.
- Generated code is untrusted input. Run it only in a disposable,
  networkless container (see
  [docs/adr/0005-disposable-execution.md](docs/adr/0005-disposable-execution.md)).

## Scope

The threat model and the separation between implemented and proposed
controls live in
[docs/security-threat-model.md](docs/security-threat-model.md).
