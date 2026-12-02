# What the bus guarantees

What a client of `planetar-broker` can and cannot rely on, written down in one place for someone
who is about to write a publisher or a subscriber.

Read from the broker's architecture notes and source on 2026-12-01, at commit `e7c56ad`. Nothing
here was measured or tested for this page. Where the source and this page disagree, the source
is right and this page needs fixing.

## In one paragraph

The broker is one single-threaded process on one machine. Every message it accepts gets one
sequence number and one timestamp, is written to a log, and is then offered to every matching
subscriber. It never blocks and never grows without bound. The price of that is that a slow
subscriber loses messages, and nobody is told.

## Identity and order

| Guarantee | Detail |
|---|---|
| One sequence number per message | Assigned on acceptance, strictly increasing, the same in the log and on every transport |
| One timestamp per message | Wall-clock time at acceptance, in nanoseconds |
| Total order | There is one writer, so the order of sequence numbers is the order of acceptance |
| Monotonic across restarts | The next sequence number is recovered from the log. If the log cannot be read, the broker skips far ahead so that a number is never used twice. Gaps can occur; reuse cannot |

The timestamp comes from the wall clock, which can step backwards. Order by sequence number,
not by time.

## The log

| Guarantee | Detail |
|---|---|
| Written before delivery | A message is appended to the log before it is offered to any subscriber |
| Whole records | Each record goes out in a single write, with a CRC32 over the message |
| Recovery after a crash | On start the broker walks the last segment record by record and stops at the first damaged one |
| Bounded size | The log directory is capped, 4 GiB by default. The oldest segments are deleted first |

What the log does **not** promise:

- **It is not flushed to disk on every message.** The broker asks the operating system to flush
  when a segment is closed: at rotation, every 64 MiB, and on clean shutdown. If the process
  dies, the operating system still has the data. If the machine loses power, messages accepted
  since the last flush can be lost.
- **A log failure does not stop the bus.** If a write to the log fails, the broker turns logging
  off and carries on delivering. Subscribers then receive messages that are not in the log.
- **It detects corruption, not tampering.** The checksum is not a signature and records are not
  chained.
- **Old messages are deleted** once the cap is reached.

## Delivery, by transport

| Transport | A publisher gets | A subscriber gets | When the subscriber is slow |
|---|---|---|---|
| TCP publish, port 12001 | No acknowledgement. A malformed frame closes the connection | | |
| TCP subscribe, port 12002 | | Every matching message, in order, while it keeps up | The broker queues up to 1 MiB for it, then discards the **oldest** queued messages |
| UDP, port 12003 | No acknowledgement. One datagram is one message | | A datagram lost before it reaches the broker is gone |
| Shared memory, subscribing | | Every matching message, in order, while it keeps up | Unread messages are overwritten by newer ones. The ring is 16 MiB |
| Shared memory, publishing | Flow control: the publisher waits when the ring is full | | Nothing is lost on this path |

So delivery to subscribers is **at most once, in order, with silent loss under load**. Delivery
into the bus is unacknowledged on TCP and UDP.

## What a subscriber cannot tell

A TCP subscriber receives the messages themselves and nothing else. The sequence number is in
the log and in the shared-memory ring's entry header, but not in what a TCP subscriber is sent.
With version 1 envelopes, **a TCP subscriber cannot detect that it missed a message.**

When the broker is run with a ring identity, it upgrades each message to version 2, which
carries the ring's identity and a per-ring sequence number. A subscriber that reads it should be
able to detect a gap; no client does so today, and this was not tested. The live
system's producers send version 1, and whether the live broker stamps version 2 is a deployment
setting.

The count of messages dropped for a subscriber is written to the broker's own log when that
subscriber disconnects. The subscriber is not told.

## Subscriptions and wildcards

The broker reads the topic from the envelope header and never looks at the payload. A
subscription matches in one of three ways:

| Pattern | Matches |
|---|---|
| `a.b.c` | Exactly that topic |
| `a.b.*` | Any topic that begins with `a.b.`, at **any depth**: `a.b.x` and also `a.b.x.y` |
| `**` | Everything |

Nothing else is a wildcard. In particular `a.b.**` is treated as a literal topic name.

The workspace's bridge has its own, different rules for patterns from browsers: there `*`
matches exactly one segment, in any position, and a trailing `**` matches the rest. So:

| Pattern | Broker | Bridge |
|---|---|---|
| `chat.pac.*` against `chat.pac.x.y` | matches | does not match |
| `vessel.**` against `vessel.ais.position` | does not match | matches |
| `chat.*.general` against `chat.pac.general` | does not match | matches |

The bridge subscribes to the broker with `**` and filters for itself, so the two rule sets do
not collide in the workspace today. A service written against one will be surprised by the
other.

## Limits

| Limit | Value |
|---|---|
| Largest message | 1 MiB |
| TCP subscribers | 256 |
| Shared-memory subscribers | 128 |
| Queue per TCP subscriber | 1 MiB |
| Ring per shared-memory subscriber | 16 MiB |
| Log segment | 64 MiB |
| Log directory | 4 GiB by default, configurable |

## The boundary

Every endpoint listens on the local machine only. The broker has no authentication, no
encryption and no notion of who a client is. Its security is that boundary. Anything that
relays to it from outside, such as a bridge, becomes the boundary.

## What this means for a client author

- **If you must not miss a message**, do not rely on a TCP subscription alone. Either read the
  version 2 sequence numbers and treat a gap as an error, or reconcile against another source.
- **If you publish over TCP**, you do not learn whether your message was accepted. A closed
  connection is the only signal of a malformed one.
- **If you need the past**, you cannot ask the broker for it. The log is on disk in a stable
  format, and reading it is up to you.
- **Order by sequence number**, not by timestamp.
- **Keep messages well under 1 MiB.**

## What the review makes of this

These are consequences of deliberate choices: a sensor bus should prefer the present to a
backlog, and should keep running when its disk fails. They are reasonable. They are also
stronger limits than the word "durable" suggests, and three of them deserve a decision:

1. **The entity graph can miss observations without knowing.** It is a TCP subscriber, and it is
   the system's record of what was seen. Either it should detect gaps, or the claim that the log
   and the graph agree should be weakened.
2. **"Written before delivery" is not "on disk before delivery".** For an audit trail that has
   to survive a power failure, the flush policy should be a setting, with its cost measured.
3. **A disabled log is silent.** The bus keeps running without its record. That should raise an
   alert, and is a natural check for [watching the live sites](proposals/03-watching-the-live-sites.md).

The two sets of wildcard rules, and replay from the log, are covered in the
[contracts review](gaps/07-contracts-and-platform.md).
