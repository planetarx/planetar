# 5. Applications

[Back to the review](README.md)

The applications show that the architecture works. They do not yet let an analyst do an
analyst's job. The gap is between watching the picture and working with it.

## What exists

- The workspace: channels per vessel, a live map, an entity view, a message tracer.
- The whale tracker: an estimate with its evidence.
- One action a user can take in the workspace: confirming a dark-vessel candidate.

## What is missing in the workspace

**History.** There is no way to see where a vessel was yesterday, or to replay an hour. The
Timeline tab is a placeholder.

**Imagery and signals.** A radar detection or camera detection appears as a line of text and a
marker. The image chip behind it cannot be viewed. The Imagery and Signal tabs are placeholders.

**Search.** A user cannot search for a vessel by name, flag or type, or ask for every vessel in
an area during a period.

**Alerts.** Nothing tells a user that something happened: a vessel went dark, entered an area,
or met another vessel. The user has to be looking.

**Areas of interest.** A user cannot draw a zone and watch it.

**Users.** There are no accounts, so no saved layouts across devices, no assignments, no record
of who confirmed what.

**The dark-vessel story end to end.** The demo shows live AIS. It does not show, in one place, a
vessel going dark and being found again by another sensor, which is the story the page at
planetar.ca tells.

**Configuration.** Operations, their static channels and one tracked vessel are written into the
source. At least two of the four operations listed have no data behind them.

**Export.** Nothing can be taken out: no report, no track file, no evidence pack.

**Mobile and accessibility.** The web workspace is built for a wide screen. Its accessibility
has not been assessed.

## What is missing in the whale tracker

- **Real vessels.** The list of whale-watch boats holds only simulated ones, so no live estimate
  can be produced.
- **Validated thresholds.** They were set by judgement and checked against one simulated
  encounter.
- **A second independent source.** Sighting reports need an API key that has not been obtained.
- **A measure of being right.** There is no comparison of estimates with confirmed sightings.

## What to add

| Add | First step | Done when |
|---|---|---|
| A replayable dark-vessel scenario in the demo | Build one scripted case from recorded data, published on simulated topics, with a button to play it | A visitor sees a vessel go dark and be re-acquired in under two minutes |
| Timeline | A time slider on the map, fed from the entity graph's history | A user can scrub back an hour |
| Imagery | Store the image chip with each radar and camera detection and show it on selection | A user can see what the detector saw |
| Search | A search box over the entity graph by name, identifier, flag and type | A vessel is found without scrolling |
| Alerts | A small rule service on the bus: went dark, entered zone, two vessels close. Alerts are messages like any other | A user is told without watching |
| Areas of interest | Draw a polygon; store it as an entity | Alerts and searches can refer to it |
| Accounts | Follows identity in [trust and access](02-trust-and-access.md) | An action records who took it |
| Configuration as data | Move operations and channels out of the source into the entity graph | A new operation needs no code change |
| Export | Download a vessel's track and the evidence behind an estimate | An analyst can put it in a report |
| Whale tracker: real vessels | Identify whale-watch boats from the recordings and operators' public fleet lists | The first live estimate appears |
| Whale tracker: scoring | Compare estimates with public sighting records after the fact | A hit rate is published |

## The scripted scenario comes first

Both filed bids send evaluators to the demo. On a quiet day they see a few dots. A scenario that
plays on demand shows the thesis whatever the harbour is doing, and it is clearly labelled as
simulated, in keeping with the rule that simulated and real data stay apart.
