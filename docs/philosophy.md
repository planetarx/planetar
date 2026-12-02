# Philosophy

These are the principles Planetar is built on. Each one came from a specific decision, and each
has consequences you can see in the code.

## 1. Every fact has a source

A picture of the world that cannot say where its facts came from cannot be trusted or corrected.

- Every message names the message that caused it.
- Every field on an entity records the observation that supplied it.
- When two sources disagree, the disagreement is recorded, not overwritten.
- An application that shows a conclusion shows the evidence for it. The whale tracker's question
  is "where are the whales, and why do we think so?"

## 2. One model of the world, shared by everything

Data pipelines, applications, access control and AI agents should all speak about the same
entities in the same terms. The data model is defined once, in a registry, and schemas, tables and
encodings are generated from it. Storage is a detail behind that model, not the model itself.

## 3. Everything is a message

Services do not call one another. They publish to the bus and subscribe to it.

- Adding a sensor is adding a publisher. Nothing else changes.
- The entity graph publishes its own changes, so it can be consumed like any sensor.
- The log of messages is the record of what happened, and the system's state can be rebuilt from
  it.
- One ingest per source per machine. Everything else subscribes.

## 4. Build the core, borrow the breadth

The parts that define the contract are written from scratch: the envelope, the bus, the data
model, identity resolution, governance. Everything that is a solved problem (databases, search,
vector stores, authentication, pipelines) is an existing open source engine behind an adapter.
The core never imports an engine directly.

## 5. Mechanism before breadth, governance before connectors

Build the thing that makes many features possible before building features one at a time. And
build lineage and access control before bringing in data at scale, because data that arrives
before them has to be governed retroactively, which rarely happens.

## 6. It should run small

The broker is one C file with no libraries. The entity graph, the marketplace and the platform
core run on a stock Node installation with no packages and no build step. The smallest
configuration of the platform runs on one machine with no network.

This is deliberate. A system that needs a cluster to start cannot go on a vessel, cannot be
audited by one person, and cannot be handed to a small team.

## 7. Open source, paid services

The code is GPLv3. The wire format is Apache-2.0 so that anyone can publish to the bus without
taking on the GPL. There is no dual licence and no contributor agreement. Revenue is meant to come
from support, hosting, integration and contracts.

For a government customer the point is sovereignty: the code can be read, run and kept without
the vendor.

## 8. Claim only what was measured

- A number is published only if it was measured, and it carries the date it was measured.
- A plan is never presented as a result.
- Scores that are poor are reported as they are.
- Statements of status are dated, because an undated status is a guess.

## 9. Keep simulated and real apart

Simulated data is published on its own topics, so it can never be stored as if it were real. The
public knowledge graph contains synthetic examples only: it demonstrates a structure and does not
publish claims about real, named parties.

## 10. Respect the terms the data comes with

Licences and law shape the design; they are not an afterthought.

- Aircraft data under the Open Database License is shown with its credit wherever it appears.
- Model weights trained on a non-commercial benchmark are used for benchmarks and demos only.
- Marine radio is not ingested, because the audio source forbids automated use without consent
  and the law restricts passing on what is overheard.

## 11. People decide

The system assembles evidence and proposes. A person reviews. Changes to the shared picture go
through registered actions that are validated and logged. An AI agent on the platform is given
those registered actions and nothing else.
