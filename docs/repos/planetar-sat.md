# planetar-sat

**Satellite radar: fetch Sentinel-1 scenes, detect vessels, track them.**

| | |
|---|---|
| Repository | <https://github.com/planetarx/planetar-sat> |
| Part of the system | 3. Sources and detectors |
| State recorded | 2026-11-23 |

## What it is

Fetches Sentinel-1 synthetic-aperture radar scenes from the Copernicus Data Space, detects vessels in them, tracks detections from one pass to the next, and publishes the results.

Two detectors exist. The original is a classical one (CFAR, a constant-false-alarm-rate threshold, with a land mask). The second is the learned detector from `planetar-fusion`, selected with `--detector learned`. The tracker links detections by greedy nearest-neighbour matching on position.

## State

As recorded on 2026-11-23; the repository's own README is the authority.

- Built. The classical detector is on `main`.
- The learned-detector hookup is on the branch `learned-detector`, not yet merged. It runs end to end on a real scene.

## Running it

```sh
make install
make test
.venv/bin/planetar-sat run --aoi salish-sea --days 3     # needs Copernicus credentials
.venv/bin/planetar-sat replay data/scenes/*.tif --acquired-at 2024-08-15T14:02:00Z
```

## Worth knowing

- Topics: `sar.chip` per detection, `track.update` per tracked vessel, and a chat line for the analyst interface.
- Replay mode stamps messages with the scene's acquisition time, so a demo of an old scene shows up at the right moment on the timeline.

## Read next

- [README](https://github.com/planetarx/planetar-sat/blob/main/README.md)

[All repositories](README.md) · [Architecture](../../ARCHITECTURE.md)
