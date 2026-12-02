# zmesg

**The wire format every Planetar service speaks.**

| | |
|---|---|
| Repository | <https://github.com/sness23/zmesg> |
| Part of the system | 1. Envelope |
| State recorded | 2026-11-23 |

## What it is

A single C header that defines the message envelope. Each message carries a UUIDv7 identifier, nanosecond timestamps, a topic, a source, and two lineage fields: a correlation id that groups related messages and a causation id that names the message which caused this one. Those two fields are what make provenance possible everywhere else in the system. The envelope can be parsed without copying.

Two versions are on the wire. Version 1 has a 66-byte fixed header. Version 2 adds a 32-byte extension holding a hybrid logical clock, so that messages from separate brokers can be ordered. Producers send version 1; the broker upgrades a message to version 2 on arrival when it is configured with a ring identity.

## State

As recorded on 2026-11-23; the repository's own README is the authority.

- Version 1 is the frozen contract that every service uses.
- Version 2 lives on the `hlc-v2` branch. Its specification is in `planetar-disruptor`.

## Worth knowing

- Licensed Apache-2.0, unlike the rest of Planetar, so that anyone can publish to the bus without taking on the GPL.
- Envelope fields are little-endian. The TCP length prefix that frames each message is big-endian. Every publisher has to respect both.
- The header offsets are copied into the broker and its tests, not shared, so a change to the format has to be made in each place.

## Read next

- [Version 2 specification](https://github.com/planetarx/planetar-disruptor/blob/main/SPEC-hlc-envelope.md)

[All repositories](README.md) · [Architecture](../../ARCHITECTURE.md)
