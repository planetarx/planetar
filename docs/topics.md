# Bus topics

Every topic found in the source of the Planetar services, with who publishes it and who
consumes it. Built on 2026-12-01 by searching the source of each repository for topic strings
and reading the code round each one. It was not checked against a running bus.

A topic is a plain string. A subscriber to a topic that nobody publishes gets no error, so this
page exists to make mismatches visible. The [review](gaps/07-contracts-and-platform.md) proposes
turning it into a machine-readable registry that a tool can check.

## Typed streams

| Topic | Published by | Consumed by | In the entity graph as |
|---|---|---|---|
| `vessel.ais.position` | `planetar-ais` | workspace, whale tracker service, mobile client, entity graph | Vessel |
| `vessel.ais.fleet` | `planetar-ais` | workspace, mobile client, entity graph | Vessel |
| `sim.vessel.ais.position` | whale tracker's simulator | whale tracker service | not ingested, by design |
| `aircraft.adsb.position` | `planetar-adsb` | the 3D client | not ingested |
| `sar.chip` | `planetar-sat` | workspace, entity graph | Detection |
| `track.update` | `planetar-sat` | workspace, entity graph | Track |
| `eo.frame` | `planetar-eo` | none found | not ingested |
| `eo.detection` | `planetar-eo` | entity graph | Detection |
| `acoustic.detect` | `planetar-acoustic` | workspace, entity graph | Detection |
| `acoustic.classify` | `planetar-acoustic` | none found | not ingested |
| `acoustic.sai` | `planetar-acoustic` (optional) | none found | not ingested |
| `acoustic.orcahello` | `planetar-acoustic/orcahello` | workspace, whale tracker service | not ingested |
| `entity.<kind>.updated` | `planetar-ontology` | the workspace's Flow view, through its catch-all subscription | its own output; skipped on ingest |
| `orca.evidence` | whale tracker service | whale tracker interface | not ingested |
| `orca.estimate` | whale tracker service | whale tracker interface | not ingested |

"Workspace" is `planetar-ui`. "Whale tracker" is `planetar-ui-orca`. "Entity graph" is
`planetar-ontology`, which ingests a topic when it starts with one of the prefixes listed for an
object type in its `registry/types.json`.

## Chat channels

Chat uses `chat.<server>.<channel>` with the schema `chat.v1.Message`.

| Topic | Published by |
|---|---|
| `chat.<server>.vessel-<MMSI>` | `planetar-ais`, one channel per vessel |
| `chat.pac.sar-detections` | `planetar-sat` |
| `chat.pac.hydrophone-alerts` | `planetar-acoustic` and its OrcaHello ingest |
| `chat.<server>.<channel>` | any user of the workspace or the mobile client |
| `chat.pac.general`, `chat.pac.ais-anomalies`, `chat.pac.eo-chips`, `chat.pac.rf-emitters` | the workspace's synthetic chat producer only |

## What the table shows

These are observations from the source, each worth a decision.

1. **Camera detections do not reach the workspace.** `planetar-eo` publishes `eo.detection` and
   the entity graph ingests it, but the workspace's detection subscriptions are radar, tracks,
   acoustic and OrcaHello. There is no camera layer on the map.
2. **Aircraft are not entities.** `aircraft.adsb.position` is consumed only by the 3D client. The
   entity graph has no aircraft type, and the workspace does not show them.
3. **Three published streams have no consumer.** `eo.frame`, `acoustic.classify` and
   `acoustic.sai` are published and nothing found subscribes to them. The acoustic classifier's
   result reaches people only as a chat line; no service consumes it as data.
4. **Two acoustic topics are defined and never published.** `acoustic.site` and `acoustic.psd`
   are named in the acoustic service's topic list; the command-line program does not publish
   them.
5. **The entity graph expects a stream nobody sends.** Its Detection type lists `rf.detection`.
   No radio-frequency source exists. The `chat.pac.rf-emitters` channel carries synthetic chat
   only.
6. **OrcaHello detections bypass the graph.** They are used by two applications and are not
   resolved into entities, so they have no provenance record there.
7. **Three graph types have no source.** Sensor and Zone, and Track beyond `track.update`, are
   declared with `entity.*` prefixes that only a synthetic publishing tool uses.
8. **`eo.reid` is reserved.** The camera service names it for cross-camera matching, which is a
   stub.
9. **Two channels on the demo are fed only by the synthetic producer** when it runs:
   `eo-chips` and `rf-emitters` have no real publisher.

## Keeping this page honest

Regenerate it when a service adds or drops a topic. The search that produced it looked for
quoted strings beginning with the known topic families in source files, outside tests. A topic
assembled at run time from parts would be missed.
