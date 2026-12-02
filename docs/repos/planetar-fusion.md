# planetar-fusion

**The research at the centre of Planetar: learning to match detections across sensors.**

| | |
|---|---|
| Repository | <https://github.com/planetarx/planetar-fusion> |
| Part of the system | The learned fusion model |
| State recorded | 2026-11-11 |

## What it is

The first funding bid proposes a model that learns, from vessels that are broadcasting AIS, what the same vessel looks like to radar, cameras and hydrophones, so that it can recognise a vessel that has stopped broadcasting. This repository is where that model is built.

Version 0 has two stages. Stage 1 is a learned vessel detector for satellite radar, trained and scored on the public xView3 benchmark. Stage 2 is the matcher that associates radar detections with AIS tracks, or flags a detection as having no AIS track.

## State

As recorded on 2026-11-11; the repository's own README is the authority.

- Stage 1 is built and tested. Best holdout score 0.253 on the xView3 scorer's aggregate metric (five input channels); 0.213 for the two-channel model that `planetar-sat` can run.
- Stage 2 has a proximity baseline, not yet a learned matcher. Its first run on a real pass gave 4 matches and 22 unmatched candidates, at low scores and not confirmed as vessels.
- The work is on the branch `stage1-xview3-detector`. `main` holds the design documents only.

## Running it

```sh
uv venv --python 3.11 .venv && uv pip install --python .venv/bin/python -e ".[dev]"
git submodule update --init      # the xView3 scorer
.venv/bin/pytest -q
```

## Worth knowing

- The xView3 data is licensed for non-commercial use with share-alike terms. Weights trained on it are for benchmarks and demos, and are not released as part of Planetar.
- These scores are well below the public leaderboard. They are progress measurements, not claims.

## Read next

- [Design](https://github.com/planetarx/planetar-fusion/blob/main/docs/DESIGN.md)
- [README and results](https://github.com/planetarx/planetar-fusion/blob/main/README.md)

[All repositories](README.md) · [Architecture](../../ARCHITECTURE.md)
