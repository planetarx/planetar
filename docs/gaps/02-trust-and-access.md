# 2. Trust and access

[Back to the review](README.md)

Planetar's argument to a government customer is that it can be trusted: every fact has a source,
every action is recorded, and access follows the data. Part of that is built. The part that
controls who may do what is built in one place and running in another.

## What exists

- Provenance in the envelope and on every entity field.
- Message tracing in the entity graph.
- Writes to the graph go through registered, validated, logged actions.
- In `planetar-platform`: an access-control gate over every read and write, markings that
  propagate along lineage, removal of a marking under approval, per-record sharing, and an audit
  log chained by hash. All with passing checks (recorded 2026-11-25).

## What is missing

**Identity.** No running service knows who is asking. The bridge, the entity graph's API and the
broker have no notion of a user. The broker listens only on the local machine, which is a
deliberate boundary; the services in front of it rely on that boundary too.

**Access control in the running system.** The gate and the markings live in the platform core.
The entity graph that serves the live sites does not use them.

**Markings on the wire.** The version 1 envelope has no field for a security marking, so a
marking cannot travel with a message through the bus. This was found in June 2026 and is still
open.

**An audit trail an outsider can verify.** The platform core chains its audit log by hash. The
broker's log is checksummed but not chained or signed, so it shows corruption, not tampering.

**Read auditing.** Writes are recorded. Who looked at what is not.

**A privacy position.** Ship positions describe vessels, and small vessels identify people.
Recordings are kept. There is no written retention period, no statement of purpose, and no
process for a request to remove data.

**A threat model.** No document says what Planetar defends against and what it does not.

**A way to report a vulnerability.** No repository has a security policy or a contact.

## What to add

| Add | First step | Done when |
|---|---|---|
| A threat model | One page: the assets, who might attack them, what is in and out of scope | It is published, and each item below cites it |
| A security policy | A `SECURITY.md` in every repository with a contact and a response time | A report has somewhere to go |
| Authentication at the edge | Decide the mechanism for the bridge and the graph API. Separate reading from writing | An unauthenticated client can do only what the public demo intends |
| Identity in the envelope | Decide whether the publisher's identity is a header field or part of the payload | A consumer can tell who published a message, and the broker can refuse one |
| Markings in the envelope | Settle the open question: a version 2 field, or in the payload | A marked message stays marked from source to screen |
| The gate in the entity graph | Put the platform core's access-control gate in front of the live graph's reads and writes | Two users with different clearances see different results from the same query |
| A tamper-evident log | Chain the broker's log records by hash, as the platform's audit log already does | Altering a past record is detectable from the log alone |
| Read auditing | Record queries against the graph, with the identity above | The question "who saw this entity?" has an answer |
| A data policy | Write down what is recorded, for how long, and why. Decide a retention period for position recordings | The policy is published and the retention is enforced by code |

## Order matters

Identity comes first. Access control, read auditing and markings all need to know who is asking.
The threat model comes before identity, so that the mechanism chosen is the one the threats
require.
