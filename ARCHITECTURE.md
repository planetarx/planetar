# Architecture

Planetar is a set of small services that communicate only by publishing messages to a shared bus.
Sensors publish what they observe. An entity graph works out which observations describe the same
real-world thing. Applications subscribe to the bus and to the graph. Because every message names
the message that caused it, any conclusion on screen can be traced back to the raw observations
behind it.

## The five layers

```mermaid
flowchart TB
  subgraph L3["3. Sources and detectors"]
    ais["planetar-ais<br/>ship positions"]
    sat["planetar-sat<br/>satellite radar"]
    eo["planetar-eo<br/>cameras"]
    ac["planetar-acoustic<br/>hydrophones"]
    adsb["planetar-adsb<br/>aircraft"]
  end
  subgraph L2["2. Bus"]
    broker["planetar-broker<br/>four transports, durable log"]
  end
  subgraph L4["4. Entity graph"]
    onto["planetar-ontology<br/>identity resolution, provenance, trace"]
  end
  subgraph L5["5. Applications"]
    ui["planetar-ui<br/>analyst workspace"]
    orca["planetar-ui-orca<br/>whale tracker"]
  end
  ais --> broker
  sat --> broker
  eo --> broker
  ac --> broker
  adsb --> broker
  broker --> onto
  onto -- "entity updates" --> broker
  broker --> ui
  broker --> orca
  onto -- "REST and WebSocket" --> ui
```

Layer 1, the envelope, is not a box in the diagram because it is the format of every arrow.

| Layer | Job | Repositories |
|---|---|---|
| 1. Envelope | One message format for everything | [`zmesg`](docs/repos/zmesg.md) |
| 2. Bus | Carry every message to every subscriber, and keep a durable log | [`planetar-broker`](docs/repos/planetar-broker.md), [`planetar-disruptor`](docs/repos/planetar-disruptor.md) |
| 3. Sources and detectors | Turn a sensor feed into observations on the bus | [`planetar-ais`](docs/repos/planetar-ais.md), [`planetar-sat`](docs/repos/planetar-sat.md), [`planetar-eo`](docs/repos/planetar-eo.md), [`planetar-acoustic`](docs/repos/planetar-acoustic.md), [`planetar-adsb`](docs/repos/planetar-adsb.md) |
| 4. Entity graph | Resolve observations into entities and remember where each fact came from | [`planetar-ontology`](docs/repos/planetar-ontology.md), [`planetar-registry`](docs/repos/planetar-registry.md), [`planetar-vaults`](docs/repos/planetar-vaults.md) |
| 5. Applications | Show people the picture and let them act on it | [`planetar-ui`](docs/repos/planetar-ui.md), [`planetar-ui-orca`](docs/repos/planetar-ui-orca.md), [`planetar-site`](docs/repos/planetar-site.md) |

### 1. The envelope

Every message is a `zmesg` envelope: a fixed binary header followed by a payload. The header
carries a unique identifier that sorts by time, nanosecond timestamps, a topic, a source, and two
lineage fields:

- the **correlation id** groups the messages that belong to one thread of work;
- the **causation id** names the one message that caused this one.

A service that reacts to a message copies that message's identifier into the causation field of
whatever it publishes. Nothing more is needed to reconstruct a chain of cause and effect later.

### 2. The bus

`planetar-broker` is a single C program. It accepts messages over TCP, UDP and shared memory, gives
each one a sequence number and a timestamp, appends it to a checksummed log on disk, and delivers
it to every subscriber. It is one process on one machine. It was built to be fast enough that the
bus is never the reason a design is rejected, and simple enough to audit.

Joining several brokers, such as one on a vessel and one ashore, is the subject of
`planetar-disruptor`. That work is research with a working prototype, not a finished system.

### 3. Sources and detectors

Each sensor type has its own service. A source service reads a feed and publishes what it finds.
Some only translate (ship positions, aircraft positions). Others run a detector first: a vessel
detector on satellite radar scenes, an object detector on camera frames, an auditory model and
classifier on hydrophone audio.

The services do not know about one another. Adding a sensor means writing one more publisher.

Four of the six sensor types planned for the maritime system exist: AIS, satellite radar, cameras
and hydrophones. Radio-frequency sensing and text reports do not.

### 4. The entity graph

`planetar-ontology` subscribes to the bus and maintains one record per real-world entity. When an
observation arrives, it decides whether this is an entity it already knows, and if so merges the
new information in, recording for every field which observation supplied it. When sources
disagree, it records the discrepancy. Every change is published back to the bus, so the graph is
itself a source.

It also indexes every envelope it sees. Given any message, it can return the messages that led to
it, the messages it led to, and the entity fields it set.

Two neighbours complete this layer. `planetar-registry` is the prototype of the data model itself:
one definition of a type from which schemas, table definitions and binary encodings are
generated. `planetar-vaults` is the long-term knowledge graph, covering ownership, flags, ports
and incidents, which changes over months and not seconds.

### 5. Applications

An application is a consumer of the bus and the graph. The analyst workspace shows each vessel as
a channel beside a live map, an entity inspector and a view that traces messages. The whale
tracker is a smaller application with its own inference service. Both reach the bus through a
small bridge that turns it into a WebSocket for the browser. [Applications](docs/apps.md) describes
them.

## Following one message

A ship near Victoria broadcasts its position. Here is what happens to it.

1. **A source publishes it.** `planetar-ais` receives the report and publishes an envelope on
   `vessel.ais.position`. The payload is the position; the envelope adds an identifier, a
   timestamp and the source.
2. **The bus sequences and logs it.** The broker gives the message a sequence number, appends it
   to the log, and delivers it to every subscriber of that topic.
3. **The entity graph resolves it.** `planetar-ontology` reads the ship's identifier, finds the
   vessel it already knows, and updates that entity's position, recording this envelope as the
   source of the new value. A vessel it has not seen becomes a new entity.
4. **The graph publishes the change.** An `entity.<kind>.updated` envelope goes back onto the bus.
   Its causation id is the identifier of the position envelope from step 1, and its correlation
   id is the entity.
5. **Applications update.** The bridge forwards both envelopes to the browser. The dot on the map
   moves and the vessel's channel shows the report.
6. **Anyone can ask why.** Selecting the entity update in the Flow view walks the causation id
   back to the position report, with the time taken at each hop.

A radar detection follows the same path with one difference at step 3: it carries no ship
identifier, so it can only be matched by where and when it was seen. If a known vessel was close
enough, the detection is offered as corroboration. If none was, it is a candidate for a vessel
that is not broadcasting. Making that match well, across every sensor type, is the research.

## Where the learned model sits

The research at the centre of the project is a model that learns to match observations of one
vessel across sensor types, using vessels that are broadcasting AIS as free training labels, so
that it can recognise a vessel that has stopped broadcasting.

In this architecture the model is a detector-layer service like any other: it consumes
observations from the bus and publishes matches and unmatched candidates, which the entity graph
then resolves. The first stage, a learned radar detector, already plugs into `planetar-sat`. The
matcher is a baseline today. See [`planetar-fusion`](docs/repos/planetar-fusion.md).

The bus, the graph and the workspace exist so that such a model can be deployed, explained and
replayed. They are infrastructure for the research, and were mostly built first.

## The wire contract

These facts are shared by every service, in every language.

| Fact | Value |
|---|---|
| Envelope byte order | Little-endian |
| TCP framing | Each message is preceded by a 4-byte length, **big-endian** |
| Envelope versions | Version 1 (66-byte header) from producers; version 2 (98 bytes, adds a hybrid logical clock) stamped by the broker when configured |
| Broker endpoints | TCP publish 12001, TCP subscribe 12002, UDP 12003, a Unix socket for shared memory |
| Channel topics | `chat.<server>.<channel>`, for example `chat.pac.vessel-<MMSI>` |
| Typed streams | `vessel.ais.position`, `vessel.ais.fleet`, `aircraft.adsb.position`, `sar.chip`, `track.update`, `eo.detection`, `acoustic.*`, `entity.<kind>.updated`, `orca.estimate` |
| Simulated data | Published under `sim.`, for example `sim.vessel.ais.position`, never on the real topic |

A consumer that subscribes to a topic nobody publishes gets no error, only silence. When wiring a
new consumer, check the topic against what the publisher actually sends. [Bus topics](docs/topics.md)
lists every topic with its publishers and consumers, and
[what the bus guarantees](docs/bus-guarantees.md) says what a client can rely on.

## The wider platform

The five layers describe the maritime system. [`planetar-platform`](docs/repos/planetar-platform.md)
generalises it.

Its idea is that different clients need different combinations of storage: one needs a graph
database and a search index, another runs on a single disconnected machine with nothing but
files. So the core is written against fourteen **storage roles**, such as canonical store, object
index, stream, audit log and work queue, each with a contract that can be tested. A client's
**manifest** names the capabilities it needs and binds a concrete engine to each role. A compiler
checks the manifest and assembles the system.

Access control is enforced at one gate that every read and write passes through. A security
marking set where data enters follows that data along its lineage to everything derived from it.

This core runs today on SQLite and plain files as a set of proof scripts. Binding it to
production engines, and bringing its access control into the live entity graph, is on the
[roadmap](ROADMAP.md).

## Deployment

The public system runs on one server. A web server terminates the three sites: it serves the
project page and the built applications as static files, and passes WebSocket and graph requests
through to the bridge and the entity graph. Behind it, one process manager runs the broker, one
ingest for each source, the entity graph and the bridges.

The rule on any machine is one ingest per source. Applications share the bus and never open their
own connection to a data provider.

## Further reading

- [Getting started](GETTING-STARTED.md): run the pieces yourself.
- [`ch13/03-ARCHITECTURE.md`](ch13/03-ARCHITECTURE.md): the reference architecture as written
  for the first bid in May 2026, with the reasoning behind each layer. Longer, and older, than
  this page.
- [`ch13/docs/architecture-diagrams.md`](ch13/docs/architecture-diagrams.md): sequence diagrams
  for the dark-vessel case.
- [`ch13/docs/glossary.md`](ch13/docs/glossary.md): the terms.
