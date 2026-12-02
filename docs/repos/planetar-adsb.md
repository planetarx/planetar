# planetar-adsb

**Live aircraft positions, published to the bus.**

| | |
|---|---|
| Repository | <https://github.com/planetarx/planetar-adsb> |
| Part of the system | 3. Sources and detectors |
| State recorded | 2026-11-08 |

## What it is

Polls the public adsb.lol service every ten seconds for aircraft within 40 nautical miles of Victoria's Inner Harbour and publishes each new position, the same way `planetar-ais` publishes vessels.

## State

As recorded on 2026-11-08; the repository's own README is the authority.

- Built and running on the live system.

## Running it

```sh
npm start
npm test        # no network needed
```

## Worth knowing

- Topic: `aircraft.adsb.position`.
- The data is under the Open Database License. Anything that displays these aircraft must show the credit "adsb.lol (ODbL 1.0)".

## Read next

- [README](https://github.com/planetarx/planetar-adsb/blob/main/README.md)

[All repositories](README.md) · [Architecture](../../ARCHITECTURE.md)
