# The repositories

Planetar is built as many small repositories, each with one job. This page lists the public ones in the order the data flows through them. Each has its own page here with what it is, its state, and how to run it.

The state on each page is dated. The repository's own README is always the authority.

| Repository | What it does |
|---|---|
| **1. Envelope** | |
| [`zmesg`](zmesg.md) | The wire format every Planetar service speaks. |
| **2. Bus** | |
| [`planetar-broker`](planetar-broker.md) | The message bus: one C program, four transports, a durable log. |
| [`planetar-disruptor`](planetar-disruptor.md) | Research and a prototype for joining many brokers into one ordered system. |
| **3. Sources and detectors** | |
| [`planetar-ais`](planetar-ais.md) | Ship positions from AIS, published to the bus. |
| [`planetar-adsb`](planetar-adsb.md) | Live aircraft positions, published to the bus. |
| [`planetar-sat`](planetar-sat.md) | Satellite radar: fetch Sentinel-1 scenes, detect vessels, track them. |
| [`planetar-eo`](planetar-eo.md) | Cameras: public webcams, with vessels detected in each frame. |
| [`planetar-acoustic`](planetar-acoustic.md) | Hydrophones: underwater sound turned into images a classifier can read. |
| **4. Entity graph** | |
| [`planetar-ontology`](planetar-ontology.md) | The live entity graph: observations in, resolved entities out. |
| [`planetar-registry`](planetar-registry.md) | The data model in one place, with everything else generated from it. |
| [`planetar-vaults`](planetar-vaults.md) | The durable knowledge graph: what is known about vessels and everything they touch. |
| **5. Applications** | |
| [`planetar-ui`](planetar-ui.md) | The analyst workspace: channels, a map, the entity graph and message tracing. |
| [`planetar-ui-orca`](planetar-ui-orca.md) | A mission application: where are the whales, and why do we think so? |
| [`planetar-site`](planetar-site.md) | The public project page at planetar.ca. |
| **The learned fusion model** | |
| [`planetar-fusion`](planetar-fusion.md) | The research at the centre of Planetar: learning to match detections across sensors. |
| **The wider platform** | |
| [`planetar-platform`](planetar-platform.md) | The design for the full platform, and a runnable core that proves the mechanism. |
| [`planetar-market`](planetar-market.md) | A catalogue for datasets and live streams, with provenance and a machine-readable licence on every listing. |
| **Funding** | |
| [`planetar-grants`](planetar-grants.md) | Every funding pursuit other than the first bid. |

This repository, `planetar`, is the documentation and the record of the first bid.

## Not listed here

Some work is not public, or not yet published:

- **Started and still local:** the AI-governance build (`planetar-govern`), airspace deconfliction for uncrewed aircraft (`planetar-airspace`), and marine VHF radio as a source (`planetar-vhf`). The [roadmap](../../ROADMAP.md) describes each.
- **Private clients:** a mobile client and a 3D client of Victoria, both of which read the same bus as the web applications.
- **Private research:** studies of how the large closed platforms work, an open source ERP in its early stages, and the customer plans.
- **A Rust port of the broker:** named, not started.
