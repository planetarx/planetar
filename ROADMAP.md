# Planetar roadmap

**Written 2026-12-01.** This is the one-page view of where Planetar is going. It summarises plans
that live in other repositories and points to them; where this file and a source disagree, the
source wins. Every status below carries the date it was recorded. Re-check the source before
acting on one, and before repeating a number outside the project.

## The ambition

Planetar began as a maritime sensor-fusion proposal. The long-term aim is larger: an open source
**operational ontology platform**, which is one semantic model of real-world entities that data
pipelines, applications, access control and AI agents all share, usable in any domain. The
reference point is what Palantir and Salesforce sell as closed platforms. Planetar's version is
GPLv3, runs on commodity hardware down to a single disconnected box, and keeps provenance for
every fact.

Dark-vessel detection is the first proving ground, not the ceiling. Each repository is a step on
the way to the platform, not a standalone product.

Three rules order the work:

1. **Mechanism before breadth.** Build the part that makes many features possible before building
   the features one at a time.
2. **Governance before connectors.** Data brought in before lineage and access control exist is
   just ETL, so those come first.
3. **Claim only what was measured.** A plan is not a result. Nothing in this file is evidence for
   a bid or a customer.

## Where things stand

| Track | State | Recorded | Source |
|---|---|---|---|
| IDEaS Challenge 13 bid (CP6-132484, $157,924) | Under evaluation | 2026-06-01 | [`ch13/docs/submission-record.md`](ch13/docs/submission-record.md) |
| IDEaS Challenge 14 bid (CP6-144220, $181,000) | Under evaluation | 2026-07-20 | `planetar-grants/planetar-fce/submission-record.md` |
| Live sites: planetar.ca, vic.planetar.ca, orca.planetar.ca | All three answer; the demo's entity graph reports healthy | 2026-12-01 | checked by HTTP request |
| Sensors | Four of the six planned are built: AIS, SAR, electro-optical, acoustic. RF and text reports are not. Live aircraft (ADS-B) were added as a seventh source | 2026-11-08 | each repository's README |
| Learned fusion model, stage 1 (SAR vessel detector) | Best holdout aggregate 0.253 on the xView3 scorer (5-channel input); 0.213 for the dual-polarisation model the pipeline can run | 2026-11-02 | `planetar-fusion/README.md` |
| Learned fusion model, stage 2 (matching SAR to AIS) | A proximity baseline runs. Its first real pass gave 4 matches and 22 unmatched candidates, at low scores and not confirmed as vessels. The learned matcher is not started | 2026-11-11 | `planetar-fusion/runs/dark-2026-11-11/report.md` |
| Platform core | A manifest compiler, 14 storage roles, 15 adapters and an access-control gate over every read and write run as proof scripts with no external services | 2026-11-25 | `planetar-platform/91-HANDOFF.md` |
| AI-governance build | Assesses the 412 systems in the federal AI Register against versioned controls | 2026-11-06 | `planetar-grants/planetar-isc-ai-governance/STATUS.md` |

## Now: to March 2027

**Keep planetar.ca up.** Both filed bids send evaluators there. After any deploy, check
`https://vic.planetar.ca/api/health`.

**The AI-governance bid** (Innovative Solutions Canada Call 004, Shared Services Canada, up to
$2M, one contract expected).

- **Not bid (decided 2026-12-08).** No external reviewer had been contacted, and the bid's
  pass/fail TRL question needs one named with title, so the 2026-12-15 readiness gate could not
  pass. The call closes 2026-12-22 without us.
- Next: build for the next call. Find a reviewer without deadline pressure and keep the
  assessor moving.
- Plan and gate: `planetar-grants/planetar-isc-ai-governance/PLAN.md`.

**NRC IRAP: on hold until Zax has cash flow** (decided 2026-06-30, re-confirmed 2026-12-08;
`planetar-grants/planetar-irap/DECISION-hold.md`). IRAP repays part of salary already paid, and
Zax has no payroll or working capital yet. Because IRAP funds the Canadian side of Eurostars,
**Eurostars Call 12 (closes 2027-03-04) is skipped.** Trackwell (Iceland) remains the strongest
partner candidate for a later Eurostars call or for Horizon Europe `HORIZON-CL3-2027-01-BM-01`
(closes 2027-11-04). Keep the R&D logs current for SR&ED (`planetar-govern/RD-LOG.md`,
`planetar-airspace/docs/RD-LOG.md`).

**The fusion model.** This is the thesis of the Challenge 13 bid, so it has to keep moving while
the bid is evaluated.

- Raise the stage 1 detection score. Training on a rented GPU is scripted and needs credit.
- Collect paired SAR and AIS data from each Sentinel-1 pass over Victoria.
- Start the stage 2 learned matcher on that data.
- The xView3 training data is non-commercial, so weights trained on it are for benchmarks and
  demos only. A model that can be released needs different training data.
- Design: `planetar-fusion/docs/DESIGN.md`.

## Next: 2027

### The platform

`planetar-platform` holds the design for parity with Palantir and Salesforce and a runnable core.
Its roadmap is dependency-ordered in eight phases. Phases 0 and 1 (contracts, manifest compiler)
are done. Phases 2 to 4 (production storage engines, governance, automation) each have a working
core. Ahead:

- **Production engines.** Bind Postgres and the other real engines behind the storage roles. The
  core so far runs on SQLite and files.
- **Governance in the live service.** Marking propagation and governed access exist in the
  platform core but not in the running `planetar-ontology` service. Carrying a security marking
  on the bus also needs a field the v1 envelope does not have.
- **The AI plane.** A metered and audited gateway for model calls, an agent runtime limited to
  registered actions, and an inbox for human approval.
- **Graph and geospatial engines,** then application builders, connectors at breadth, and
  delivery to disconnected sites. These are deliberately last.

Source: `planetar-platform/90-ROADMAP.md`. The design counted 609 features to match, 19% of them
built, on 2026-06-09. That figure has not been recounted.

### The bus

- **Envelope v2.** A hybrid logical clock in the header, so messages from separate rings can be
  ordered without a coordinator. The broker can stamp it today; producers still send v1.
- **The distributed bus.** The one unproven bet is that clock-ordered rings merged optimistically
  converge with no coordinator. Phase 0 and the first half of phase 1 are committed. The
  recovery work in phase 1b is unfinished and has a failing test. Later phases add a small
  control plane and the disconnected-vessel case. Source: `planetar-disruptor/ROADMAP.md`.
- **A Rust port of the broker.** Named, not started.

### Sensors and maritime applications

- **The two missing modalities.** RF and text reports are in the Challenge 13 thesis and are not
  built.
- **Marine VHF.** Blocked on permissions, not on code: the candidate audio source bars automated
  use without consent, and Canadian law restricts passing on intercepted radio traffic. The
  first step is private listening only. Source: `planetar-vhf/README.md`.
- **The whale tracker** at orca.planetar.ca infers whale positions from whale-watch boat
  behaviour and hydrophone detections. It is the model for mission applications: a small app on
  the shared bus that shows the evidence for every estimate.
- **Clients.** A mobile client and a 3D client of Victoria exist as private repositories.

### Beyond maritime

The platform claim is only credible with a second and third domain. Three are in progress:

- **AI governance** (`planetar-govern`): requirements as versioned, machine-checkable controls,
  and reassessment triggered when a requirement changes. It is the subject of the bid above.
- **Airspace deconfliction for uncrewed aircraft** (`planetar-airspace`): requirements are
  written, no code yet. The aim is to reach a demonstrated prototype before the Canadian Army's
  next call.
- **A further non-marine application.** Research on what organisations have built on Palantir
  has produced a shortlist. No candidate has been tested with a buyer.

Research into how the large closed platforms work, and into an open source ERP built a piece at
a time, runs alongside in private repositories.

### Customers and money

- **The model:** the code is GPLv3; revenue comes from support, hosting, integration and
  contracts. There is no dual licence.
- **Geography:** no US bids. Canada first, then the rest of the world (decision D7, 2026-11-03).
- **First customers:** two plans run side by side. One is maritime. The other offers Planetar as
  an open fallback for organisations that depend on Palantir. Both were researched and neither
  had been sent to anyone as of 2026-11-14.
- **Grants** remain the main funding route for now. The dashboard is `planetar-grants/README.md`.

## Later

- Connectors at breadth: hundreds of data sources. Routine work, and pointless before governance.
- Delivery to accredited and disconnected environments: signed bundles, staged rollout, fleet
  management.
- Vessels that go offline for hours and rejoin with a backlog, handled as a normal case by the
  bus.
- A learned fusion model trained only on data that permits release.

## Open decisions

| Decision | Detail |
|---|---|
| Equity funding | Whether to take dilutive investment. No deadline |
| Scope of the no-US rule | Whether it covers US private foundations as well as US government bids |
| Publishing `planetar-govern` | Local only until the founder approves |
| A resubmission to Emergent Ventures | Invited after the 2026-07-24 decline; depends on the rule above |

Decisions on record: `planetar-grants/planetar-brainstorm/DECISIONS.md`.

## What this roadmap leaves out

A roadmap lists intentions. [What Planetar is missing](docs/gaps/README.md) is a critical review
of the system as it stands on 2026-12-01: automated testing, monitoring, access control in the
running services, a first run for newcomers, and the other things that plans tend to omit.

## Where the detailed plans live

| Subject | Source |
|---|---|
| Platform phases | `planetar-platform/90-ROADMAP.md`, `planetar-platform/91-HANDOFF.md` |
| Fusion model | `planetar-fusion/docs/DESIGN.md`, `planetar-fusion/README.md` |
| Distributed bus | `planetar-disruptor/ROADMAP.md` |
| Funding pursuits and deadlines | `planetar-grants/README.md` and each workspace's README |
| AI-governance bid | `planetar-grants/planetar-isc-ai-governance/` |
| Airspace | `planetar-airspace/docs/DESIGN.md`, `planetar-grants/planetar-minerva/THESIS.md` |
| Customer plans | `planetar-grants/planetar-customers/`; named contacts are kept in a private repository |
| The long-arc reasoning | `ROADMAP-palantir-parity.md` in the founder's docs vault (not in any repository) |
| Dated status write-ups and session logs | The founder's docs vault (not in any repository); latest Planetar write-up 2026-11-05 |

## Keeping this file honest

- Update a row's date when you update its state. A row without a fresh date is a guess.
- The two IDEaS bids have different theses. Challenge 13 is the learned fusion model; Challenge
  14 is the provenance and compliance layer. Plans written for one must not be quoted as the
  other's.
- This repository is public. Names of people, budgets and contact lists belong in the private
  repositories.
