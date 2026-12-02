# planetar-ui-orca

**A mission application: where are the whales, and why do we think so?**

| | |
|---|---|
| Repository | <https://github.com/planetarx/planetar-ui-orca> |
| Part of the system | 5. Applications |
| State recorded | 2026-11-05 |

## What it is

Estimates where whales are round Victoria from the behaviour of whale-watching boats in live AIS and from hydrophone detections of orca calls. Every estimate lists the evidence behind it.

It is the model for a mission application on Planetar: a small interface and an inference service that subscribe to the shared bus, add their own topics, and never open their own connection to a data provider.

## State

As recorded on 2026-11-05; the repository's own README is the authority.

- Version 1 is built and live at [orca.planetar.ca](https://orca.planetar.ca).
- No real whale-watch vessels are listed yet, so live estimates wait on that list. The thresholds were set by judgement and checked only against a simulated encounter.

## Running it

```sh
npm run dev             # interface, bridge and inference service
npm run test:service
npm test                # Playwright
```

## Worth knowing

- Topics: `orca.evidence` and `orca.estimate`.
- Simulated boats are published on `sim.vessel.ais.position`, so the entity graph and the analyst workspace never store them.

## Read next

- [Design](https://github.com/planetarx/planetar-ui-orca/blob/main/docs/superpowers/specs/2026-10-31-planetar-ui-orca-design.md)
- [Wire contract](https://github.com/planetarx/planetar-ui-orca/blob/main/docs/CONTRACT.md)

[All repositories](README.md) · [Architecture](../../ARCHITECTURE.md)
