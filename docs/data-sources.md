# Data sources and their terms

Every external source of data, imagery, models and code that Planetar's services depend on, with
the licence or terms as recorded in the repositories on 2026-12-01.

The "recorded" column says where the term comes from. Where it says **not recorded**, no
repository states the terms, and they need to be read and written down before the source is
relied on. Nothing on this page is legal advice.

## Live data

| Source | Used by | Terms as recorded | What it requires or forbids | Recorded in |
|---|---|---|---|---|
| aisstream.io (ship positions) | `planetar-ais` | **Not recorded** | Unknown. The live sites depend on it, and positions are stored | — |
| A local AIS receiver | `planetar-ais` (optional) | Own reception | Nothing from a provider. Radio law on use of what is received may apply | `planetar-ais` README |
| adsb.lol (aircraft) | `planetar-adsb` | Open Database License 1.0 | Show the credit "adsb.lol (ODbL 1.0)" wherever the data appears. A public database derived from it must carry the same licence | `planetar-adsb` README |
| Sentinel-1 radar, via Copernicus Data Space | `planetar-sat` | **Not recorded** | To confirm. Copernicus data is generally free to use with a credit line | — |
| OrcaHello detections (Orcasound) | `planetar-acoustic/orcahello`, shown by the workspace and the whale tracker | CC BY-NC-SA 4.0 | Credit "Orcasound (orcasound.net)". Link to the audio and never re-host it. Non-commercial: get permission before any paid use | `planetar-acoustic` README |
| BC Ferries terminal webcams | `planetar-eo` | Commercial use restricted | Acceptable for research. Confirm with the operator before production use | `planetar-eo/docs/SOURCES.md` |
| CHEK and harbour-authority live streams | `planetar-eo` | Same caveat as above | Same | same |
| Hakai Institute wharf webcam | `planetar-eo` | Open under the institute's terms | Cite "Hakai Institute, Victoria Wharf webcam" in anything derived | same |
| Cruise port live stream | `planetar-eo` | Public broadcast | Same commercial-use caveat | same |
| Hydrophone audio (public archives) | `planetar-acoustic` | **Not recorded** per source | Unknown | — |
| Marine VHF audio | `planetar-vhf` (not built) | The candidate archive forbids automated use without permission; Canadian law restricts divulging intercepted traffic | Not used. See the [repository page](repos/planetar-vhf.md) | `planetar-vhf` README |

## Map and display

| Source | Used by | Terms as recorded | Recorded in |
|---|---|---|---|
| Esri World Dark Gray basemap | workspace, mobile client | The map shows the credit "Esri, HERE, Garmin, © OpenStreetMap contributors". The terms of use themselves are **not recorded** | `planetar-ui` source |

## Training data and models

| Source | Used by | Terms as recorded | What it means | Recorded in |
|---|---|---|---|---|
| xView3 radar benchmark | `planetar-fusion` | CC BY-NC-SA | Weights trained on it are for benchmarks and demos only, and are not released with Planetar | `planetar-fusion` design |
| xView3 scoring code | `planetar-fusion` (vendored) | BSD-3-Clause | May be redistributed with its notice | `planetar-fusion` |
| Global Fishing Watch data | considered for `planetar-fusion` | Non-commercial | Not to be released as part of Planetar | `planetar-fusion` design |
| Ultralytics YOLO (code and pretrained weights) | `planetar-eo` | **Not recorded** | To confirm. Ultralytics publishes under AGPL-3.0, which has consequences for a service offered over a network and for the licence of the combined work | — |
| CAR-FAC auditory model (after Lyon; Google reference code) | `planetar-acoustic` | **Not recorded** | To confirm whether code was reused or reimplemented | — |

## Government data (the AI-governance build)

| Source | Terms as recorded | Recorded in |
|---|---|---|
| Government of Canada AI Register | Open Government Licence – Canada | `planetar-govern` README |
| Algorithmic Impact Assessment questionnaire | MIT | same |
| Privacy Act text (Justice Laws) | Pinned by hash; reproduction terms **not recorded** | same |

## What this page shows

1. **The source the live demo depends on most has no recorded terms.** Ship positions from
   aisstream.io are displayed publicly and stored. Read the provider's terms and record them.
2. **The whale tracker displays non-commercial data.** Orcasound's licence is non-commercial and
   share-alike. A public research demo fits. A paid service built on it needs permission first.
3. **The camera detector may carry a stronger licence than the project.** If the YOLO dependency
   is AGPL-3.0, that should be a deliberate choice, or the detector should be replaced.
4. **Webcam operators have not been asked.** The notes say research use is fine and production
   use needs confirmation. The live system is a public demo cited in funding bids, which is
   somewhere between the two.
5. **Credits are handled case by case.** Aircraft data carries its credit in every message.
   Nothing equivalent exists for the other sources, and no page on the live sites lists them.

## What to add

- A credits page on the live sites listing every source and its required attribution.
- A `NOTICE` file in each service repository naming its sources and their terms.
- A recorded decision, with the date and the text read, for each row marked "not recorded".
- An attribution field in every payload that carries third-party data, as the aircraft payload
  already has.
