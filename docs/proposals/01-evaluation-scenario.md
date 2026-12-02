# Proposal 1: an evaluation scenario for dark-vessel detection

[Proposals](README.md) · answers [the fusion model review](../gaps/01-fusion-model.md)

## The problem

There is no number that says how well Planetar finds a vessel that is not broadcasting. The one
real run so far produced "4 matched, 22 unmatched", and nobody can say how many of the 22 are
vessels, false alarms, or vessels whose AIS was simply not received.

Real dark vessels cannot be the ground truth, because by definition nobody knows where they are.

## The idea

Make vessels dark on purpose. Take a satellite pass for which AIS was recorded. Choose some of
the vessels that were broadcasting, and hide their AIS from the matcher. The matcher should then
report the radar detections of those vessels as having no AIS. Because the hidden vessels'
positions are known, the answer can be scored.

This is the same trick the model's design uses for training: vessels with AIS are free labels.

## What already exists

- `planetar-ais` records every position to dated files.
- `planetar-sat detect` writes detections for a scene.
- `planetar_fusion.associate` takes both and labels each row `matched`, `dark` (a detection with
  no AIS in reach) or `unseen` (AIS inside the footprint, not detected).

The scenario is a wrapper round these three.

## What to build first

1. **A frozen dataset.** Pick the passes with recorded AIS. Copy the detections, the AIS for a
   window round each pass, and the scene footprint into one directory with a manifest of file
   hashes. Record which detector checkpoint produced the detections.
2. **A hiding step.** Given a seed and a fraction, remove all AIS for a random subset of vessels
   inside the footprint. Write the list of hidden vessels and where each was at the radar
   instant.
3. **A scorer.** Run `associate` on the reduced AIS, then compare:

   | Outcome | Meaning |
   |---|---|
   | A `dark` row near a hidden vessel | Found: a true positive |
   | A hidden vessel with no detection near it | Missed by the detector |
   | A hidden vessel's detection matched to a different vessel's AIS | A wrong match |
   | A `dark` row near no hidden vessel | Unknown: a false alarm, a real dark vessel, or missed AIS reception. Count it, do not score it |

4. **One command and one report.** It prints recall on hidden vessels, the wrong-match rate, the
   detector's miss rate, and the count of unknowns, averaged over several seeds, with the dataset
   hash and the checkpoint.

## Done when

- The command runs from a clean clone plus the dataset and prints the same numbers twice.
- The proximity baseline's numbers are recorded with a date. They are the bar the learned
  matcher has to clear.

## Not in the first version

- Cameras and hydrophones.
- Any claim about real dark vessels. The unknown rows stay unknown.
- Re-identifying a vessel across passes.

## Open questions

- **Is there enough data?** One harbour and a satellite pass every few days may give only tens of
  vessels per pass. If the numbers are too small to mean anything, the scenario needs a busier
  area or a public AIS archive, and the licence of that archive then matters.
- **Does hiding at random flatter the system?** A vessel that really goes dark may behave
  differently from an ordinary one with its AIS removed. The scenario measures matching, not
  intent, and should say so.
- **How good must the detector be first?** If it misses most small vessels, the scenario mostly
  measures the detector. Report the detector's miss rate separately so the two are not confused.
- **Where does the dataset live?** The recordings are large and their redistribution terms are
  [not recorded](../data-sources.md).
