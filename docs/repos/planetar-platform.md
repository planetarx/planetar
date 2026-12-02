# planetar-platform

**The design for the full platform, and a runnable core that proves the mechanism.**

| | |
|---|---|
| Repository | <https://github.com/planetarx/planetar-platform> |
| Part of the system | The wider platform |
| State recorded | 2026-11-25 |

## What it is

The plan for growing Planetar from a maritime system into a general platform comparable to Palantir's and Salesforce's. The central idea is that a client's system is described by a manifest: the capabilities it needs resolve to storage roles (a canonical store, a search index, a work queue and so on, fourteen in all), and each role is bound to a concrete engine. The core code speaks only to the roles, never to an engine.

The repository holds the design (a catalogue of 609 features to match, four reference client architectures, sample adapters for production engines) and a zero-dependency core in TypeScript: a manifest compiler, fifteen adapters that need no external service, an access-control gate over every read and write, and an automation engine.

## State

As recorded on 2026-11-25; the repository's own README is the authority.

- The core runs as proof scripts, all passing: two client manifests boot, every adapter passes a shared conformance suite, and the governance, automation and durability suites pass.
- Marking removal under approval and per-record sharing were added in November 2026.
- Production engines such as Postgres are designed with sample code, not yet bound.

## Running it

```sh
npm run boot:edge
npm run boot:enterprise
npm run conformance
npm run governance
npm run automation
```

## Worth knowing

- Needs Node 22.18 or later. No runtime dependencies.
- The feature counts in the parity matrix date from June 2026 and describe Planetar's side only. They are not a claim of equivalence.

## Read next

- [Architecture overview](https://github.com/planetarx/planetar-platform/blob/main/00-ARCHITECTURE-OVERVIEW.md)
- [Roadmap](https://github.com/planetarx/planetar-platform/blob/main/90-ROADMAP.md)
- [Current state](https://github.com/planetarx/planetar-platform/blob/main/91-HANDOFF.md)

[All repositories](README.md) · [Architecture](../../ARCHITECTURE.md)
