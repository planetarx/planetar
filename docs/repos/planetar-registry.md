# planetar-registry

**The data model in one place, with everything else generated from it.**

| | |
|---|---|
| Repository | <https://github.com/planetarx/planetar-registry> |
| Part of the system | 4. Entity graph |
| State recorded | 2026-09-19 |

## What it is

A prototype of the canonical data model. One registry entry for a type, such as a vessel, generates a JSON Schema, a TypeScript interface, a SQLite table definition and a compact binary field dictionary for the envelope. None of the generated forms defines the model; the registry does.

Fields added by third parties must carry a namespace prefix, which the generated schema enforces. A second demo resolves a radar detection with no ship identifier against known vessels, using rules read from the registry.

## State

As recorded on 2026-09-19; the repository's own README is the authority.

- A working prototype: two demos, both passing.

## Running it

```sh
node demo.mjs          # one type through every layer
node demo-fusion.mjs   # two types and identity resolution
```

## Worth knowing

- No dependencies.

## Read next

- [README](https://github.com/planetarx/planetar-registry/blob/main/README.md)

[All repositories](README.md) · [Architecture](../../ARCHITECTURE.md)
