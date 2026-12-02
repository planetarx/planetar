# The repositories

Planetar is built as many small repositories, each with one job. The public ones are listed first, in the order the data flows through them, and the non-public ones after. Each has its own page here with what it is, its state, and how to run it.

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

## Not public

These are private, unpublished, or not repositories at all. Each has a page describing what it is; the code or documents themselves are not available.

| Name | Availability | What it is |
|---|---|---|
| [`planetar-govern`](planetar-govern.md) | Local only, not yet published | AI governance: government requirements as versioned controls, checked against registered AI systems. |
| [`planetar-airspace`](planetar-airspace.md) | Local only, not yet published | Airspace deconfliction for uncrewed aircraft, in four dimensions. |
| [`planetar-vhf`](planetar-vhf.md) | Local only, not yet published | Marine VHF radio as a source: listen, transcribe, publish. |
| [`planetar-flutter`](planetar-flutter.md) | Private repository | The mobile client: operations, channels and a live vessel map on a phone. |
| [`planetar-ue`](planetar-ue.md) | Private repository | The 3D client: a walkable Victoria with live aircraft. |
| [`planetar-broker-rust`](planetar-broker-rust.md) | Private repository | A planned Rust port of the broker. |
| [`planetar-sap`](planetar-sap.md) | Private repository | An independent open source ERP, built one piece at a time. |
| [`planetar-salesforce`](planetar-salesforce.md) | Private repository | Research: how Salesforce's core platform works, from public evidence. |
| [`planetar-palantir`](planetar-palantir.md) | Private repository | Research: how Palantir's platforms work, from public sources. |
| [`planetar-customers`](planetar-customers.md) | Private repository | The plan for Planetar's first customers. |
| [`planetar-private`](planetar-private.md) | Private repository | Everything that names people or carries confidential business detail. |
| [`planetar-usecases`](planetar-usecases.md) | Working directory, not a git repository | Research: what has been built on Palantir, and which non-marine application Planetar should build next. |
| [`planetar-research`](planetar-research.md) | Working directory, not a git repository | Earlier research notes and a local sandbox for the Palantir Ontology. |

There is also `planetarx`, a placeholder repository with no source in it.
