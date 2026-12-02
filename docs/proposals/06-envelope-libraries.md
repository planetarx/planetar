# Proposal 6: one envelope library per language

[Proposals](README.md) · answers [the contracts review](../gaps/07-contracts-and-platform.md)

## The problem

The envelope's binary layout is written out by hand, with its byte offsets, in at least twelve
files across ten repositories (found by search on 2026-12-01):

| Language | Files |
|---|---|
| JavaScript | `planetar-ais/src/zmesg.mjs`, `planetar-adsb/src/zmesg.mjs`, `planetar-acoustic/orcahello/zmesg.mjs`, `planetar-ui/bridge/zmesg.mjs`, `planetar-ui-orca/bridge/zmesg.mjs` |
| TypeScript | `planetar-ontology/src/codec/zmesg.ts`, `planetar-platform/adapters/broker/stream.ts` |
| Python | `planetar-sat/src/planetar_sat/bus/zmesg.py`, `planetar-eo/src/planetar_eo/bus/zmesg.py`, `planetar-acoustic/src/planetar_acoustic/bus/zmesg.py` |
| C | the `zmesg` header itself, and copies of its offsets in `planetar-broker.c`, its shared-memory consumer and `tests/zmesg-test.h` |

The private mobile client has its own as well. Nothing checks that these agree with one another
or with the header. A second envelope version is already on the wire, and most of these copies
were written for the first.

## The proposal

Two things, in this order.

### 1. Conformance vectors

A directory in the `zmesg` repository holding example messages: each as a binary file and as a
JSON file saying what it should decode to. Cover both versions, empty and long strings, the
largest timestamps, a payload with multi-byte characters, and a few malformed messages that must
be rejected.

Then one test in each of the twelve places that decodes every vector and encodes it back. This
changes no production code. It will show whether the copies already disagree.

### 2. Three packages

| Package | Replaces | Published as |
|---|---|---|
| `zmesg` for JavaScript and TypeScript | the seven JavaScript and TypeScript copies | An npm package with no dependencies, usable by the no-build TypeScript services |
| `zmesg` for Python | the three Python copies | A package on PyPI, standard library only |
| The C header | the copied offsets in the broker | Included directly, as a git submodule or a vendored file with a check that it matches |

Each package offers the same small surface: encode, decode, frame for TCP with the big-endian
length prefix, and a publisher that connects and reconnects. Each is tested against the vectors.

## Steps

1. Write the vectors from the C header, which is the definition.
2. Add the vector test to each existing copy. Record what fails.
3. Extract the best JavaScript copy into the package. Move one service onto it, then the rest.
4. The same for Python.
5. Replace the broker's copied offsets with the header.
6. Delete the copies.

## Done when

- A search for hand-written envelope offsets finds only the header and the packages.
- Changing the format means changing the header, the vectors and three packages.

## Not in the first version

- Other languages. The mobile client's Dart copy stays until there is a second Dart user.
- Schemas for payloads. That is [proposal 7](07-topic-registry.md).

## Open questions

- **Version 2 for producers.** Should the libraries be able to write version 2, or only read it,
  given that the broker does the stamping?
- **The licence.** The header is Apache-2.0 so that anyone may publish to the bus. The packages
  should carry the same licence, or that purpose is lost.
- **Zero dependencies.** Several services run with no installed packages at all. Either the
  package is vendored into them, or that property is given up for this one dependency.
- **Where the packages live.** The `zmesg` repository is under a personal account, not the
  project's organisation.
