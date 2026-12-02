# Proposal 8: a dark-vessel scenario that plays on demand

[Proposals](README.md) · answers [the applications review](../gaps/05-applications.md)

## The problem

The project page describes a vessel going dark and being found again by radar, camera and
hydrophone. The demo it links to shows live ship positions, and on a quiet day a few dots. A
visitor, including an evaluator of a funding bid, never sees the thing the project is about.

## The proposal

A scripted scenario that plays in the demo when a visitor asks for it, labelled as simulated
throughout.

### What the visitor sees

1. A vessel under way, broadcasting, with its channel and its dot on the map.
2. Its broadcasts stop. After a set time the dot turns grey and an alert appears: last seen
   here, at this time.
3. A radar detection appears some distance on, with no identity.
4. The system proposes that the two are the same vessel, and shows why: the distance, the
   elapsed time, and the speed that implies.
5. A camera detection and a hydrophone detection add to the evidence.
6. The visitor opens the trace and follows the proposal back to each observation behind it.

It runs in about two minutes.

### How it works

The whale tracker already does most of this. Its simulator reads a scenario file and publishes
positions on `sim.vessel.ais.position`, a separate topic, so that nothing simulated is ever
stored as real.

Extend that pattern:

- A scenario file lists timed events of several kinds: positions, a radar detection, a camera
  detection, an acoustic detection.
- A simulator publishes each on the `sim.` counterpart of its real topic.
- The workspace gains an operation named for the scenario, which subscribes to the `sim.`
  topics and nothing else. Everything in it carries a visible "simulated" label.
- A button starts the scenario. Each visitor gets their own run.

## The hard part

The interesting step, proposing the match and showing the evidence, is done by the entity graph,
and the graph deliberately ignores `sim.` topics.

Three options:

| Option | For | Against |
|---|---|---|
| A second graph instance, with its own database, that ingests only `sim.` topics | Real code produces the result. Nothing simulated touches the real graph | One more service to run and watch |
| Script the graph's outputs in the scenario file | Simple | The demo would show a recording of a result, not the system producing one. That undercuts the point |
| Let the real graph ingest simulated data, marked | One service | Breaks the rule that simulated and real stay apart |

The first is the honest one.

## Steps

1. Write the scenario from a real track in the recordings, so the movement is plausible.
2. Generalise the whale tracker's simulator to several event types.
3. Stand up the second graph instance for simulated topics.
4. Add the scenario operation and its label to the workspace.
5. Add the per-visitor start button.
6. Make "Watch a vessel go dark" the first thing on the demo.

## Done when

- A first-time visitor sees a vessel go dark and be re-acquired, with evidence, in two minutes,
  without instructions.
- Every screen of it says it is simulated.

## Not in the first version

- The learned matcher. The scenario uses whatever matching the graph has today. When the matcher
  improves, the same scenario shows it.
- More than one scenario.

## Open questions

- **Does a simulated scenario help or hurt with evaluators?** It shows the intended behaviour
  clearly. It must not be mistaken for a result. The labelling has to be impossible to miss.
- **Per-visitor runs.** Each needs its own stream of events and its own view of the graph, or
  visitors will see one another's scenarios.
- **Should it use the data from [proposal 1](01-evaluation-scenario.md)?** A real pass with a
  vessel's AIS hidden would be a demonstration on real data, which is stronger, if a clear
  example exists.
