# planetar-eo

**Cameras: public webcams, with vessels detected in each frame.**

| | |
|---|---|
| Repository | <https://github.com/planetarx/planetar-eo> |
| Part of the system | 3. Sources and detectors |
| State recorded | 2026-09-19 |

## What it is

Pulls frames from public webcams round Victoria (ferry terminals, the harbour, a research wharf), runs a YOLO object detector over each frame, and publishes the vessel detections.

Matching the same vessel across different cameras is planned; that part of the code is a stub.

## State

As recorded on 2026-09-19; the repository's own README is the authority.

- Built: sources, detector and publisher.
- Cross-camera re-identification is not built.

## Running it

```sh
make install-all
.venv/bin/planetar-eo sources -c configs/sources.victoria.yaml
.venv/bin/planetar-eo probe   -c configs/sources.victoria.yaml -s hakai.victoria_wharf -n 5
.venv/bin/planetar-eo run     -c configs/sources.victoria.yaml --broker 127.0.0.1:12001
```

## Worth knowing

- Topic: `eo.detection`.
- `probe` saves annotated images so you can see the detector working before connecting it to the bus.

## Read next

- [README](https://github.com/planetarx/planetar-eo/blob/main/README.md)

[All repositories](README.md) · [Architecture](../../ARCHITECTURE.md)
