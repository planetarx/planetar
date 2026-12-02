# What Planetar is missing

A critical review of the whole system, written 2026-12-01, and what should be added as a result.

The [roadmap](../../ROADMAP.md) says where the project intends to go. This review asks a different
question: looking at what exists today, what is weak, absent or unproven? Some answers are
already on the roadmap. Many are not, because they are the unglamorous things a roadmap leaves
out.

## How the review was done

By reading: every repository's README and guidance files, the design documents, the deployment
configuration, and parts of the source. Counts were taken across the 16 public code repositories
on 2026-12-01. Nothing was run, no test suite was executed, and nobody outside the project was
interviewed. Treat each finding as a claim to check, with the evidence given beside it.

## The short version

Planetar's infrastructure is ahead of its thesis, its engineering is ahead of its operations, and
both are ahead of anyone but the founder being able to use it.

1. **The research claim is the least built part.** The bus, the graph and the workspace work.
   The learned model that the first bid is about has a detector scoring 0.253 on its benchmark
   and no learned matcher yet.
2. **Nothing checks the system but one person.** No repository has automated tests on push, no
   service is monitored, and an outage of the entity graph once went unnoticed for months.
3. **A newcomer cannot get it running with confidence.** The steps exist as of today but have
   never been run on a clean machine, the broker runs on Linux only, and the design documents
   that the READMEs cite are in a private notebook.
4. **The governance story is in the wrong place.** Access control and marking propagation are
   built and tested in the platform core, and absent from the services that are actually
   running.

## The ten things to add first

Ordered by what unblocks the most, not by size.

| # | Add | Why first | Detail |
|---|---|---|---|
| 1 | A learned matcher trained on the paired radar and AIS data already being recorded | It is the thesis. Everything else supports it | [Fusion model](01-fusion-model.md) |
| 2 | A fixed evaluation scenario for dark-vessel detection, with ground truth and a published score | Without it there is no way to say the system got better | [Fusion model](01-fusion-model.md) |
| 3 | Automated tests on every push, in every repository | Sixteen repositories, none with it | [Operations](03-operations.md) |
| 4 | Monitoring and alerting for the live sites | Two filed bids depend on the demo being up | [Operations](03-operations.md) |
| 5 | Authentication and access control at the bridge and the graph API | Required before any real user or any real data | [Trust and access](02-trust-and-access.md) |
| 6 | One command that starts the whole stack, on any operating system | The single largest barrier to a newcomer | [Developer experience](04-developer-experience.md) |
| 7 | One client library per language for the envelope, with a shared conformance test | The wire format is re-implemented by hand in at least eight places | [Contracts and platform](07-contracts-and-platform.md) |
| 8 | The design documents, published | Ten public repositories cite documents no reader can open | [Open source readiness](06-open-source.md) |
| 9 | Merged branches and tagged releases | The thesis code is not on `main` in two repositories | [Developer experience](04-developer-experience.md) |
| 10 | Governance in the running entity graph | It is the stated differentiator and it is not deployed | [Trust and access](02-trust-and-access.md) |

Drafts of how to do the first of these are under [proposals](../proposals/README.md).

## The areas

| Page | Covers |
|---|---|
| [1. Fusion model](01-fusion-model.md) | The research: detector, matcher, missing sensors, evaluation, releasable weights |
| [2. Trust and access](02-trust-and-access.md) | Authentication, access control, markings, audit, privacy |
| [3. Operations](03-operations.md) | Automated testing, monitoring, deployment, backups, a second machine |
| [4. Developer experience](04-developer-experience.md) | Running it, building on it, releases, repository hygiene |
| [5. Applications](05-applications.md) | Unfinished parts of the workspace and the whale tracker; what a user still cannot do |
| [6. Open source readiness](06-open-source.md) | What a contributor or adopter looks for and does not find |
| [7. Contracts and platform](07-contracts-and-platform.md) | The envelope, topics, the data model, the bus beyond one machine, the platform core |

## What is strong

A review that lists only gaps misleads. These are real and should be protected:

- Provenance is built in from the envelope up, not added afterwards.
- The services are small, have few or no dependencies, and can each be read in a sitting.
- Claims are dated and conservative, and poor scores are published.
- The platform core proves its mechanism with runnable checks, not diagrams.
- Licences and legal limits on data are taken seriously in the design.

## Keeping this current

When an item is done, say so on its page with the date and a link to the evidence, and remove it
from the table above. When the review is repeated, write a new dated section; do not silently
rewrite this one.
