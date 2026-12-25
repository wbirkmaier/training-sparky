# Typed delivery protocol (example)

Status: Implemented but not fully validated. The 100-run native handoff
gate is still open.

The lab's delivery path replaces free-form diff parsing with typed
artifacts:

```mermaid
flowchart TD
    task[Task definition] --> builder[Builder draft<br/>typed file map]
    builder --> tests[Tests in disposable container]
    tests --> reviewer[Independent reviewer<br/>separate context]
    reviewer -->|accept| accepted[Accepted draft]
    reviewer -->|repair| builder
    accepted --> audit[Second offline Docker audit]
```

Rules:

- Drafts are typed file maps, not free-form text to be parsed.
- Behaviour is proven in a disposable, networkless container (ADR 0005).
- The reviewer uses a separate context from the builder.
- Acceptance requires review and recheck, not just a passing test run.
- Generated code executes only in the disposable environment.

Open work: typed builder-artifact transport is still being hardened, and
native handoffs remain intermittent.
