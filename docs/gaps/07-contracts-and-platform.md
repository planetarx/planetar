# 7. Contracts and platform

[Back to the review](README.md)

Planetar's services agree with one another by convention. That has worked while one person
writes all of them. It will not survive a second team, and it is already the cause of the
project's most characteristic failure: a feed that is silently empty.

## What exists

- A frozen envelope format and a version 2 extension with a written specification.
- Topic naming conventions.
- A prototype registry that generates schemas, types, table definitions and binary encodings
  from one definition.
- A platform core with fourteen storage roles, each with a testable contract.
- A working prototype of two brokers joined by a relay.

## What is missing

**One implementation of the envelope.** The header layout is written out by hand in the broker,
its shared-memory consumer, its tests, the bridges of two applications, the entity graph, the
platform's broker adapter, and the publishers in each Python service. A change to the format
must be made in each. Nothing checks that they agree.

**Checked topics.** A topic is a string. A consumer that subscribes to a topic nobody publishes
gets no error. A first [hand-built list of topics](../topics.md) now exists and already shows
nine mismatches, including published streams with no consumer and a stream the entity graph
expects that nobody sends. Nothing checks it automatically.

**Checked payloads.** Payloads are JSON whose shape is agreed in a README. The registry that
could generate and validate them is a prototype that the running services do not use.

**Schema evolution.** One document describes how the AIS payload may change. There is no general
rule for versioning a payload, and no way for a consumer to say which version it understands.

**Backpressure and delivery guarantees, stated.** These are now written down in
[what the bus guarantees](../bus-guarantees.md), read from the source. Writing them down showed
three things worth a decision: a TCP subscriber such as the entity graph cannot tell that it
missed a message; the log is flushed to disk at rotation and shutdown, not per message; and the
broker and the bridge use different wildcard rules.

**Replay as a feature.** The broker logs everything, and the log is the stated source of truth,
but a consumer cannot ask the broker for messages from a point in the past.

**More than one machine.** The bus is one process on one host. Joining brokers is a prototype
whose recovery path is unfinished.

**The platform core connected to anything.** The core runs on SQLite and files as a set of
checks. No production storage engine is bound to it, and no running Planetar service is built on
it. The maritime system and the platform are two codebases that share ideas.

**A current count.** The platform's feature inventory, 609 items with 19% built, dates from June
2026.

## What to add

| Add | First step | Done when |
|---|---|---|
| Envelope conformance vectors | A file of example messages in binary with their decoded form, in the envelope's repository | Every implementation is tested against the same file |
| Client libraries | See [developer experience](04-developer-experience.md) | The eight hand-written copies become two or three packages |
| A topic registry | One file listing each topic, its publisher, its payload schema and whether it is simulated | A tool can report publishers without subscribers and the reverse |
| Payload schemas from the registry | Generate the schemas for the existing AIS, radar, camera and acoustic payloads from registry entries | A publisher's test fails when its payload drifts |
| A versioning rule for payloads | Generalise the AIS document's change protocol | Every payload names its schema version |
| A written delivery contract | State what the broker guarantees on each transport: ordering, durability, behaviour under load | A client author does not need to read the C |
| Replay from the log | A subscribe request that starts from a sequence number or a time | A consumer that restarts catches up without a gap |
| Finish the recovery path | Fix the failing test in the relay's retransmission work | A lost message no longer stalls finalisation |
| One service on the platform core | Rebuild the entity graph's storage on the core's canonical-store role | The live system runs through the platform's access-control gate |
| One production engine | Bind PostgreSQL to the roles it can serve | The same checks pass on it as on SQLite |
| A recount | Re-score the feature inventory | The figure carries a 2026-12 or later date |

## The decision underneath

The entity graph and the platform core overlap. Both hold entities, both run actions, both
record provenance. Either the graph moves onto the core, or the core stays a design study. The
longer both grow separately, the more it costs to join them. "One service on the platform core"
in the table is that decision, and it deserves to be made deliberately and written down.
