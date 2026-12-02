# planetar

Planetar is Zax Analytics' open source platform for fusing many data sources into one
provenance-tracked picture of real-world entities. Its first application is maritime: a learned
cross-modal model that re-identifies vessels which have switched off AIS ("dark vessels").

This repository is the place to get up to speed: what Planetar is, where it stands, and where it
is going. It also keeps the record of the first funding bid. It holds Markdown only. The code lives in the sibling `planetar-*` repositories of the
[`planetarx`](https://github.com/planetarx) GitHub organisation, and the wire format in
[`sness23/zmesg`](https://github.com/sness23/zmesg).

**Last updated: 2026-12-01.**

## Status

| Item | State |
|---|---|
| IDEaS CFP6 Challenge 13, Component 1a (`W7714-248676/013`) | Submitted 2026-05-30, replaced 2026-06-01 by **CP6-132484** (TRL 2 → 3, $157,924). Under evaluation. Record: [`ch13/docs/submission-record.md`](ch13/docs/submission-record.md) |
| Live sites | [planetar.ca](https://planetar.ca) (project page), [vic.planetar.ca](https://vic.planetar.ca) (analyst demo, live AIS round Victoria), [orca.planetar.ca](https://orca.planetar.ca) (whale tracker) |
| Standing obligation | planetar.ca must stay up and usable by evaluators; the bid cites it |
| Other funding pursuits | Tracked in [`planetarx/planetar-grants`](https://github.com/planetarx/planetar-grants), not here |
| Where Planetar is going | [`ROADMAP.md`](ROADMAP.md) |

The submitted text under `ch13/submission/` is filed. Do not edit it as if it were a draft.

## Start here

| If you want | Read |
|---|---|
| To try it yourself | [Getting started](GETTING-STARTED.md) |
| How the system fits together | [Architecture](ARCHITECTURE.md) |
| Why it is built this way | [Philosophy](docs/philosophy.md) |
| What you can use today | [Applications](docs/apps.md), or go straight to [vic.planetar.ca](https://vic.planetar.ca) |
| What each repository does | [Repositories](docs/repos/README.md), one page each |
| Where Planetar is going | [Roadmap](ROADMAP.md) |
| What is weak or missing | [Critical review](docs/gaps/README.md) |
| The first funding bid, as filed | [`ch13/`](ch13/README.md) |

## The code

Planetar is many small repositories, each with one job. Data flows down this table.

| Layer | Repositories |
|---|---|
| 1. Envelope | [`zmesg`](docs/repos/zmesg.md) |
| 2. Bus | [`planetar-broker`](docs/repos/planetar-broker.md), [`planetar-disruptor`](docs/repos/planetar-disruptor.md) |
| 3. Sources and detectors | [`planetar-ais`](docs/repos/planetar-ais.md), [`planetar-sat`](docs/repos/planetar-sat.md), [`planetar-eo`](docs/repos/planetar-eo.md), [`planetar-acoustic`](docs/repos/planetar-acoustic.md), [`planetar-adsb`](docs/repos/planetar-adsb.md) |
| 4. Entity graph | [`planetar-ontology`](docs/repos/planetar-ontology.md), [`planetar-registry`](docs/repos/planetar-registry.md), [`planetar-vaults`](docs/repos/planetar-vaults.md) |
| 5. Applications | [`planetar-ui`](docs/repos/planetar-ui.md), [`planetar-ui-orca`](docs/repos/planetar-ui-orca.md), [`planetar-site`](docs/repos/planetar-site.md) |
| The learned fusion model | [`planetar-fusion`](docs/repos/planetar-fusion.md) |
| The wider platform | [`planetar-platform`](docs/repos/planetar-platform.md), [`planetar-market`](docs/repos/planetar-market.md) |
| Funding | [`planetar-grants`](docs/repos/planetar-grants.md) |

The first bid cites the repositories as they stood at the git tag `submission-2026-05-30`. Much
has been built since.

## Licence

The Planetar code repositories are GPLv3, except `zmesg` (the wire format), which is Apache-2.0.
This repository holds proposal documents, not software, and carries no licence.
