# planetar-vaults

**The durable knowledge graph: what is known about vessels and everything they touch.**

| | |
|---|---|
| Repository | <https://github.com/planetarx/planetar-vaults> |
| Part of the system | 4. Entity graph |
| State recorded | 2026-07-25 |

## What it is

A file-based knowledge graph with the vessel at the centre. Flag states, registries, operating companies, owners, captains, cargo, ports and incidents are each their own record, linked to one another. Every fact records its source and its status.

Where `planetar-ontology` holds what the sensors see right now, this holds what is known over years. A Python tool builds a SQLite index and a data-quality report from the files.

## State

As recorded on 2026-07-25; the repository's own README is the authority.

- Phases 1 and 2 are done: the record format, a seed set of records, the index and the report.
- An MCP server and the exchange with the live graph are designed, not built.

## Running it

```sh
python3 tools/index.py --report data-quality.md
```

## Worth knowing

- The public content is synthetic. It is a demonstration of the structure. Real adverse claims about named parties do not go in the public repository.

## Read next

- [Design](https://github.com/planetarx/planetar-vaults/blob/main/docs/DESIGN.md)
- [Record format](https://github.com/planetarx/planetar-vaults/blob/main/docs/CONVENTIONS.md)

[All repositories](README.md) · [Architecture](../../ARCHITECTURE.md)
