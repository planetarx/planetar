# Applications

What you can open and use today, and how an application is put together.

## The analyst workspace — [vic.planetar.ca](https://vic.planetar.ca)

The main demonstration: live vessel traffic round Victoria, British Columbia.

It is laid out like a team chat application, because that is a form people already know how to
read.

- **Servers** on the far left are operations, each an area of interest.
- **Channels** are the things in that operation. Every vessel has its own channel, created when
  it first appears, and so does each sensor feed.
- **The map** shows current positions.
- **The inspector** shows the resolved entity for whatever is selected: its identifiers, its
  latest attributes, and where each came from.
- **The Flow view** draws the live graph of which services are publishing to which topics, and
  traces any single message back through the messages that caused it.

The live feed is thin, on the order of a hundred or two positions an hour across some sixty
vessels as measured on 2026-11-05, because it depends on community-run receivers. The map is
filled on load from the entity graph's last known positions.

Code: [`planetar-ui`](repos/planetar-ui.md).

## The whale tracker — [orca.planetar.ca](https://orca.planetar.ca)

A mission application with one question: where are the whales round Victoria right now, and why
do we think so?

Whale-watching boats behave in a recognisable way near whales: several boats from different
operators slow down and hold position near the same point. The tracker reads that behaviour from
AIS, combines it with hydrophone detections of orca calls from the public OrcaHello service, and
places an estimate on the map with a list of the evidence behind it. An estimate from boats alone
is labelled "whales", not "orca", because boats cannot tell you the species.

As of 2026-11-05 the list of real whale-watch vessels is empty, so live estimates wait on that
list, and the thresholds have been checked only against a simulated encounter.

Code: [`planetar-ui-orca`](repos/planetar-ui-orca.md).

## The project page — [planetar.ca](https://planetar.ca)

A single static page that explains the project and links to the two sites above.

Code: [`planetar-site`](repos/planetar-site.md).

## Other clients

A [mobile client](repos/planetar-flutter.md) and a [3D client of Victoria](repos/planetar-ue.md)
read the same bus as the web applications. They are not public.

## Services without a screen

- **The entity graph** serves its objects, their provenance and message traces over REST and a
  WebSocket feed. The workspace is one client; anything else can be another.
  See [`planetar-ontology`](repos/planetar-ontology.md).
- **The data catalogue** serves listings with a provenance manifest and a machine-readable
  licence. See [`planetar-market`](repos/planetar-market.md).

## How an application is built

The whale tracker is the pattern to copy.

1. **Subscribe, never ingest.** The application reads AIS and hydrophone detections from the bus.
   It does not open its own connection to a data provider.
2. **Put the reasoning in a service.** A small inference service subscribes to the inputs and
   publishes its conclusions on topics of its own (`orca.evidence`, `orca.estimate`).
3. **Publish the evidence with the conclusion.** Each estimate carries what led to it.
4. **Bridge to the browser.** A read-only bridge turns the relevant topics into a WebSocket feed.
5. **Simulate on separate topics.** Test scenarios publish under `sim.`, so nothing fake is ever
   stored as real.

The application itself stays small because the bus, the sources and the entity graph already
exist. That is the argument for the platform.
