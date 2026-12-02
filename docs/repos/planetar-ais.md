# planetar-ais

**Ship positions from AIS, published to the bus.**

| | |
|---|---|
| Repository | <https://github.com/planetarx/planetar-ais> |
| Part of the system | 3. Sources and detectors |
| State recorded | 2026-11-23 |

## What it is

Reads AIS, the position broadcast that ships transmit, for a named operating area and publishes it. Each vessel gets its own chat channel in the analyst interface, and every position also goes out on a typed stream for the map, the entity graph and the fusion work.

It can read from a synthetic fleet (no key needed), from the aisstream.io service, or from a local receiver that forwards raw AIS sentences over UDP. One connection can serve several operating areas at once.

## State

As recorded on 2026-11-23; the repository's own README is the authority.

- Built. The live sites use the aisstream.io source.
- Every position received is also recorded to dated files, as ground truth for matching against satellite radar.

## Running it

```sh
npm start                  # synthetic Victoria fleet
OP=hormuz npm start        # second operating area
npm run start:aisstream    # live, needs AISSTREAM_API_KEY
npm test
```

## Worth knowing

- Topics: `vessel.ais.position`, `vessel.ais.fleet`, and `chat.<server>.vessel-<MMSI>`.
- One AIS ingest per machine. Applications get AIS by subscribing to the bus, never by opening their own connection to the provider.

## Read next

- [README](https://github.com/planetarx/planetar-ais/blob/main/README.md)

[All repositories](README.md) · [Architecture](../../ARCHITECTURE.md)
