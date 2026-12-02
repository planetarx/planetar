# planetar-broker

**The message bus: one C program, four transports, a durable log.**

| | |
|---|---|
| Repository | <https://github.com/planetarx/planetar-broker> |
| Part of the system | 2. Bus |
| State recorded | 2026-11-23 |

## What it is

A single-threaded message broker written in C11 in one source file. It accepts messages over TCP, UDP and shared memory at the same time, and delivers them to subscribers over TCP and shared memory. Every message is appended to a write-ahead log with a CRC32 checksum before it is delivered.

Whatever transport a message arrives on, the broker gives it one sequence number and one timestamp. Those travel with it to the log and to every consumer, so any observer sees the same identifiers for the same message.

## State

As recorded on 2026-11-23; the repository's own README is the authority.

- Built and tested.
- Linux only: it depends on `epoll`, `eventfd` and `memfd_create`. It has no external libraries.
- The log is capped at 4 GiB by default.

## Running it

```sh
make            # build
make test       # unit, functional and clock tests
make perf       # benchmark
make debug      # rebuild with AddressSanitizer and UBSan
```

## Worth knowing

- Ports: TCP publish 12001, TCP subscribe 12002, UDP 12003, and a Unix socket for the shared-memory handshake.
- To run a second broker beside a live one, set `PORT_BASE`, `SHM_PATH` and `WAL_DIR`. A plain `./planetar-broker` binds the live ports.

## Read next

- [README](https://github.com/planetarx/planetar-broker/blob/main/README.md)

[All repositories](README.md) · [Architecture](../../ARCHITECTURE.md)
