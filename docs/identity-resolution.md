# How identity is resolved today

What the running system does when it decides that two observations are the same thing. This is
the step the whole project is about, so it is worth stating exactly, without the plans.

Read from `planetar-ontology` at commit `1a406dd` on 2026-12-01. The four behaviours marked
**checked** were reproduced that day with a throwaway script against an in-memory store. The
rest is from reading. The live figures came from the demo's public read API.

## In one paragraph

A vessel is recognised by an exact identifier: its MMSI, IMO number or call sign. Anything that
carries one of those is folded into that vessel's record, field by field, with the source of
each field kept. A detection with no identifier is compared with where each known vessel would
be if it had held its last course and speed, and attached to the nearest within 1.5 nautical
miles. That second rule is a hand-written baseline. It is not the learned model the Challenge 13
bid proposes to build, and it has the faults listed below.

## Step 1: observations with an identifier

1. The topic decides the type. `vessel.ais.*` is a Vessel.
2. The type's identifier fields are read from the payload: `mmsi`, `imo`, `callsign`.
3. Any existing entity holding one of those exact values is a candidate, with a score of 1.0.
4. With a candidate, the observation is merged into it. Without one, a new entity is created.

There are four possible outcomes in the code's vocabulary: merge, link, review and new. Only
merge and new can occur. Nothing produces a score between 0 and 1, so nothing is ever sent for
review.

### How fields are merged

Each field of an entity records which observation set it, from which source, with what
confidence and when.

| Situation | Result |
|---|---|
| The field is new | It is set |
| The incoming confidence is higher | The incoming value wins |
| The confidences are equal | The newer value wins |
| The incoming confidence is lower | The stored value stays |
| Two different sources disagree | The winner is chosen as above, and a discrepancy record is kept with both claims |

A payload that states no confidence gets 0.5. The AIS source states none.

### What this step does not do

- **No approximate matching.** A vessel reported under a changed or mistyped identifier becomes
  a second entity. Names are not compared.
- **No handling of conflicting identifiers.** An observation carrying the MMSI of one vessel and
  the call sign of another is merged into one of them without a warning, and the call sign then
  points at both. **Checked.**
- **No merging or splitting of entities afterwards.** No code was found that joins two entities
  later found to be the same, or separates one found to be two.
- **All three identifiers count equally,** though an MMSI can be reused or falsified and a call
  sign is weaker still.

## Step 2: detections with no identifier

A radar, camera or acoustic detection is a Detection. It is stored as an observation. If its
payload has `lat` and `lon` and no `mmsi`, the dark-vessel rule runs:

1. Take up to 1,000 vessels, most recently updated first.
2. Move each forward from its last position along its last course at its last speed, for the
   time between its last update and the detection.
3. Keep those within 1.5 nautical miles of the detection.
4. Score each from 0.5 at the edge to 0.9 at the centre. Take the best.
5. Record a `reacquisition` link from the vessel to the detection, with the score, the distance
   and the gap. Move the vessel to the detection's position and set its status to `reacquired`.

Every step is recorded, so the evidence for a match can be shown. That part is sound.

### Faults in this rule

| # | Fault | Consequence |
|---|---|---|
| 1 | It does not ask whether the vessel is dark. Any vessel is a candidate, including one that reported a second ago | A detection beside a broadcasting vessel marks that vessel "reacquired". **Checked** |
| 2 | The match is applied at once. A score of 0.5 to 0.9 is below the 0.95 the first step requires to merge, and there is no review | A guess becomes the vessel's recorded position |
| 3 | The match writes the position with the match score as its confidence. AIS reports carry 0.5 | The vessel's later AIS positions lose to the guess. Its position and status stay frozen while its speed and course keep updating, and each later report adds discrepancy records. **Checked** |
| 4 | Acoustic detections carry the position of the hydrophone, not of the vessel | A match would move the vessel to the hydrophone |
| 5 | There is no limit on the gap | A vessel last seen days ago is projected in a straight line for days |
| 6 | Each detection is matched on its own | Two detections can claim one vessel, and one vessel's detection can be given to another |
| 7 | Nothing ever sets the status `dark-suspected`, which the "confirm dark vessel" action is written for | The action's intended flow never begins |
| 8 | Camera detections carry no position | They are stored and never matched |

Faults 1 and 3 together would be serious in a busy harbour: a routine detection near any vessel
would pin that vessel in place in the graph.

### Is this happening on the live demo?

On 2026-12-01 the live graph held 2,350 entities, and a query for vessels with the status
`reacquired` returned none. So the rule has not left a mark there. Why not was not established:
the detectors that publish positions may not be running on that server, or may not have
produced a detection near a vessel.

The map draws vessels from the bus, not from the graph, so a frozen position would show in the
entity inspector and in the positions used to fill the map when it first loads.

## Step 3: the offline matcher

`planetar-fusion` has a separate matcher, run by hand on a satellite pass. It pairs radar
detections with recorded AIS inside a 500-metre gate and labels the rest `dark` or `unseen`.
It writes a report. It is not connected to the graph, so nothing it finds appears in the demo.

## What to do

In order:

1. **Stop the rule moving vessels.** A match should record a proposed link, and leave the
   vessel's position alone. This removes faults 2, 3 and 4 at once.
2. **Make "dark" a state the system sets.** A vessel becomes `dark-suspected` when its reports
   stop for longer than is normal for it. Only such vessels are candidates. This removes
   fault 1 and gives the confirm action something to act on. What "normal" is was measured:
   see [how long vessels are normally silent](#how-long-vessels-are-normally-silent).
3. **Bound the gap and the search.** Stop projecting after a set time, and widen the radius
   with the gap, since uncertainty grows.
4. **Send middling scores to review.** The vocabulary already has the word.
5. **Assign detections to vessels jointly,** one to one, across a pass.
6. **Detect conflicting identifiers** and record them as discrepancies.
7. **Measure it.** The [evaluation scenario](proposals/01-evaluation-scenario.md) scores the
   offline matcher. The same hidden-vessel data can score this rule, and that number is the
   baseline the learned model has to beat.

A first version of the first two is written and tested on the branch
`fix/reacquisition-proposals` of `planetar-ontology` (2026-12-01, 50 tests passing): a match
records a proposed link and does not move the vessel, and only a vessel silent for 30 minutes
is a candidate. It does not yet set `dark-suspected`. The branch is not merged or deployed, so
the description above is still what runs.

## How long vessels are normally silent

Measured on 2026-12-01 from the AIS recordings: 496,487 positions from 1,594 vessels over 32.3
days (2026-10-30 to 2026-12-02 UTC), round Victoria and the waters to its east. A gap is the
time between one vessel's consecutive reports. Gaps over six hours are counted as the vessel
leaving and are left out.

| Group | Median gap | 95% of gaps are under | Over 10 min | Over 30 min | Over 60 min |
|---|---|---|---|---|---|
| All vessels | 5.0 min | 48 min | 28.8% | 9.6% | 3.6% |
| Class A transponders | 3.5 min | 28 min | 18.5% | 4.6% | 1.6% |
| Class B transponders | 12.0 min | 89 min | 57.2% | 23.4% | 9.1% |
| Under way, over 0.5 knots | 3.0 min | 16 min | 10.9% | 2.1% | 1.1% |
| Stationary | 7.3 min | 63 min | 41.0% | 14.7% | 5.3% |

What a threshold would let through:

| Silent for | Such silences per day | Heard again within the next hour | Vessels silent this long at a random moment |
|---|---|---|---|
| 10 min | 4,503 | 88% | 124 of 189 |
| 30 min | 1,592 | 74% | 82 of 189 |
| 60 min | 684 | 55% | 57 of 189 |

The last column is the median over 399 random moments, out of the vessels heard in the previous
six hours. It overstates somewhat, because it includes vessels that had sailed out of the
recorded area.

What this shows:

- **Silence is the normal state on this feed.** The feed as a whole did not stop: across the
  month there was one pause longer than five minutes, of about six minutes, and the median time
  between any two reports was 3.6 seconds. The silences are per vessel, which points to patchy
  receiver coverage and not to transponders being switched off.
- **No single threshold separates "dark" from "not heard".** At 30 minutes, three in four
  silent vessels are heard again within the hour.
- **Thirty minutes is a floor for vessels under way,** beyond 98% of their normal gaps. It fits
  Class B and moored vessels poorly at any value.
- **The better test is per vessel:** compare the present silence with that vessel's own usual
  gap, or with how well receivers cover the place it was last heard. With the present feed, a
  silent vessel is weak evidence on its own, and the evaluation has to account for that.

## How this relates to the bid

The Challenge 13 bid proposes to build a learned model that does this matching. This page
describes the baseline that exists before that work. The [fusion model review](gaps/01-fusion-model.md)
covers what the learned model needs.
