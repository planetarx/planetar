# planetar-broker-rust

**A planned Rust port of the broker.**

| | |
|---|---|
| Availability | Private repository |
| Part of the system | Bus |
| State recorded | 2026-11-08 |

## What it is

The intention is a second implementation of the bus in Rust that preserves the C broker's wire contract exactly, so that existing publishers and subscribers keep working: the same envelope, the same framing, the same ports, the same log format.

## State

As recorded on 2026-11-08.

- A project scaffold only. No broker code and no recorded design decisions.

## Running it

```sh
cargo build
cargo test
```

## Worth knowing

- The C broker in `planetar-broker` is the reference. Its protocol test clients can be pointed at another implementation as a conformance check.

[All repositories](README.md) · [Architecture](../../ARCHITECTURE.md) · [Roadmap](../../ROADMAP.md)
