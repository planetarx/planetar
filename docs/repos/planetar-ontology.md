# planetar-ontology

**The live entity graph: observations in, resolved entities out.**

| | |
|---|---|
| Repository | <https://github.com/planetarx/planetar-ontology> |
| Part of the system | 4. Entity graph |
| State recorded | 2026-09-19 |

## What it is

Subscribes to the bus, decides which observations describe the same real-world thing, and keeps one entity for each, with a record of where every field came from. It serves the graph over REST and a WebSocket feed, and publishes each change back to the bus so other services can react.

It also indexes the metadata of every envelope it sees, which lets it answer the question "what led to this?" for any message: its causes, its effects, and the entity fields it set. Writes go through registered action types, which are validated and audited.

## State

As recorded on 2026-09-19; the repository's own README is the authority.

- Build phases 1 to 9 are done, with 48 tests.
- Runs on the live system; the demo's map and graph views read from it.

## Running it

```sh
npm test        # in-memory stores, safe beside a running instance
npm start
npm run publish-synth
```

## Worth knowing

- Runs TypeScript directly on Node 22.18 or later, with no dependencies and no build step.
- Use one writer per database file. A second instance pointed at the same file will contend for the lock.

## Read next

- [README](https://github.com/planetarx/planetar-ontology/blob/main/README.md)

[All repositories](README.md) · [Architecture](../../ARCHITECTURE.md)
