# planetar-disruptor

**Research and a prototype for joining many brokers into one ordered system.**

| | |
|---|---|
| Repository | <https://github.com/planetarx/planetar-disruptor> |
| Part of the system | 2. Bus |
| State recorded | 2026-11-23 |

## What it is

The design question is how many brokers, each fast on its own machine, can behave like one logically ordered system without a coordinator in the hot path. The proposed answer is to let synchronised clocks do the sequencing, to make most shared state mergeable in any order, and to use consensus only for control decisions such as membership.

The repository holds the reasoning (`FIRST-PRINCIPLES.md`), the mechanism (`ARCHITECTURE.md`), two literature surveys, the version 2 envelope specification, and a prototype relay in `phase0/`.

## State

As recorded on 2026-11-23; the repository's own README is the authority.

- Phase 0 is built: two brokers, a relay between them, and a merge that converges to the same state as a single ordered view. Results are in `phase0/RESULTS.md`.
- The first half of phase 1 (sealing a finished prefix) is committed.
- The second half (recovering lost messages) is unfinished and has a failing test.

## Running it

```sh
make -C phase0
make -C phase0 test         # unit tests
make -C phase0 test-integ   # needs a built planetar-broker
```

## Worth knowing

- The README's first status line still says no code exists. The section further down is the current one.

## Read next

- [Start here](https://github.com/planetarx/planetar-disruptor/blob/main/FIRST-PRINCIPLES.md)
- [Roadmap](https://github.com/planetarx/planetar-disruptor/blob/main/ROADMAP.md)
- [Results](https://github.com/planetarx/planetar-disruptor/blob/main/phase0/RESULTS.md)

[All repositories](README.md) · [Architecture](../architecture.md)
