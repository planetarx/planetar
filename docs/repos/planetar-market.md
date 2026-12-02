# planetar-market

**A catalogue for datasets and live streams, with provenance and a machine-readable licence on every listing.**

| | |
|---|---|
| Repository | <https://github.com/planetarx/planetar-market> |
| Part of the system | The wider platform |
| State recorded | 2026-07-27 |

## What it is

A data marketplace that indexes data without hosting it. A publisher lists a dataset or a stream and sets terms. Every listing carries a provenance manifest and a licence expressed in ODRL, a W3C standard that software can read, so that a buyer, or a buyer's software agent, can check what it is allowed to do before fetching anything.

## State

As recorded on 2026-07-27; the repository's own README is the authority.

- The catalogue and publishing are built, with 20 tests: types, the licence mapper, the provenance manifest, an eligibility gate, the catalogue API, and notice-and-takedown.
- Delivery, metering and payment are not built.

## Running it

```sh
npm test
npm run seed
npm start        # catalogue API on port 4100
```

## Worth knowing

- The design assumes a legal review before third-party listings or payments go live.

## Read next

- [Thesis](https://github.com/planetarx/planetar-market/blob/main/THESIS.md)
- [Design](https://github.com/planetarx/planetar-market/blob/main/DESIGN.md)

[All repositories](README.md) · [Architecture](../../ARCHITECTURE.md)
