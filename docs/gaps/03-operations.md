# 3. Operations

[Back to the review](README.md)

Planetar runs as one person's system: started by hand, checked by looking, and repaired when
noticed. Two filed bids point evaluators at the live demo, so this is the area where a small
amount of work removes the most risk.

## What exists

- A process manager restarts services that stop.
- A written deployment procedure: fetch, reset to the main branch, rebuild, restart.
- A health endpoint on the entity graph.
- The entity graph refuses to open a corrupt database, and the broker caps the size of its log.
  Both were added after incidents.

## What is missing

**Automated tests on push.** Of the 16 public code repositories, none has a workflow that runs
its tests when code is pushed (counted 2026-12-01). Most have tests or runnable checks. They run when someone
remembers.

**Monitoring.** Nothing checks the live sites and tells anyone when they fail. In 2026 the
entity graph on the public server was down for months before it was noticed, because the map and
chat do not depend on it.

**Alerting on thin data.** The AIS feed is sometimes sparse. A stopped feed and a quiet harbour
look the same from outside.

**Redundancy.** The public system is one server. There is no second machine, no tested restore,
and no stated recovery time.

**Backups.** The entity graph is a single database file. The position recordings exist in one
place. There is no documented backup.

**Repeatable deployment.** Deployment is a person following steps over a remote shell.
Configuration that matters, including a provider key, lives only in the running process
manager's memory of how it was started.

**Reproducible builds.** There are no container images and no pinned build environment.

**Performance tracking.** The published benchmark is from April 2026 and was taken on the
broker's predecessor. The measurement on the current broker's TCP path was described at the time
as indicative, and its raw results were not kept.

**Capacity knowledge.** Nobody has measured how many vessels, messages per second or connected
browsers the public system can take.

## What to add

| Add | First step | Done when |
|---|---|---|
| Tests on every push | Add one workflow file per repository that runs the existing test command | A failing test blocks a merge in all 16 |
| External checks of the live sites | A scheduled job outside the server requests each site and the graph's health endpoint | A failure sends a message within minutes |
| A freshness check | Alert when no position has arrived for longer than the feed's normal gap | A stopped ingest is distinguishable from a quiet day |
| Backups | Copy the graph database and the recordings off the server on a schedule | A restore has been performed once and timed |
| Deployment as a script | Turn the written procedure into one command per service, checked into the site repository | A deploy needs no memory of the steps |
| Configuration on disk | Move secrets and settings out of the process manager's captured environment into a protected file | The server can be rebuilt from the repositories and that file |
| Container images | One image per service, built by the same workflow that runs the tests | The stack starts from images on a machine with nothing else installed |
| A current benchmark | Re-run the broker benchmark on the current code, keep the raw output in the repository | Every published latency figure has a file behind it |
| A load test | Replay recorded AIS at ten and a hundred times real speed | The limits are written down |
| A second site | Bring the stack up from images on another machine | The demo survives the loss of the first server |

## What to do this week

The external check of the live sites. It needs no change to any repository, and it protects the
one obligation that is live today.
