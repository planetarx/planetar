# planetar-acoustic

**Hydrophones: underwater sound turned into images a classifier can read.**

| | |
|---|---|
| Repository | <https://github.com/planetarx/planetar-acoustic> |
| Part of the system | 3. Sources and detectors |
| State recorded | 2026-11-23 |

## What it is

Takes hydrophone audio and runs it through a model of the inner ear (a CAR-FAC cochlear cascade, after Richard Lyon) to produce stabilised auditory images. A propeller's blade rate and shaft rate show up in those images as stable patterns, so an ordinary image classifier can work on them. The result for each clip is published to the bus.

A second, separate service in `orcahello/` polls OrcaHello, the public orca-call detector run by Orcasound, and publishes its detections.

## State

As recorded on 2026-11-23; the repository's own README is the authority.

- Built: ingest, auditory images, presence gate, classifier interface and publisher.
- The OrcaHello poller runs on the live system.

## Running it

```sh
make install
make test
make run-sai
```

## Worth knowing

- Topics: the `acoustic.*` family, including `acoustic.orcahello`.
- One OrcaHello poller per machine; applications subscribe to the bus.

## Read next

- [README](https://github.com/planetarx/planetar-acoustic/blob/main/README.md)

[All repositories](README.md) · [Architecture](../../ARCHITECTURE.md)
