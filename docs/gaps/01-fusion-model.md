# 1. The fusion model

[Back to the review](README.md)

The first bid's thesis is a learned model that matches observations of one vessel across sensor
types, trained on vessels that are broadcasting AIS, so that it can recognise one that has stopped.
This is the least built part of Planetar, and the part an evaluator will ask about first.

## What exists

| Item | State | Recorded |
|---|---|---|
| Stage 1: learned radar detector | Best holdout aggregate 0.253 (five channels); 0.213 for the two-channel model the pipeline can run | 2026-11-02 |
| Stage 2: matching radar to AIS | A proximity baseline: place each AIS vessel at the radar instant, assign one-to-one within a distance. No learning | 2026-11-11 |
| First real pass | 4 matched, 22 unmatched candidates, low scores, none confirmed as vessels | 2026-11-11 |
| Paired data | AIS has been recorded since 2026-10-30; radar passes are fetched | 2026-11-23 |
| Matching in the live entity graph | A separate hand-written rule: project each vessel along its last course and attach a detection within 1.5 nautical miles. It has faults, set out in [how identity is resolved today](../identity-resolution.md) | 2026-12-01 |

## What is missing

**A learned matcher.** The contribution the bid describes is not started. The design
(`planetar-fusion/docs/DESIGN.md`) specifies it; the code is a distance threshold.

**A detector good enough to build on.** 0.253 is far below the public leaderboard for the same
benchmark. Detections near shore are especially weak. A matcher trained on poor detections will
learn the detector's errors.

**Ground truth for "dark".** An unmatched radar detection is a vessel without AIS, or a false
alarm, or a vessel whose AIS was simply not received. The system cannot yet tell these apart,
and the AIS feed is known to be thin. Until it can, "22 dark candidates" measures receiver
coverage as much as vessel behaviour.

**A fixed evaluation.** There is no agreed scenario, dataset and metric against which the whole
dark-vessel pipeline is scored. Each run is described in prose.

**Four of the six sensor types in the model.** The model design covers radar and AIS. Cameras
and hydrophones produce detections but are not inputs to any matching. Radio-frequency sensing
and text reports are not built at all. Matching one vessel across cameras is a stub.

**Weights that can be released.** The detector is trained on data licensed for non-commercial
use. Nothing trained on it can ship with a GPLv3 project or go to a customer.

**Calibrated confidence.** The bid promises calibrated, explainable identity. Nothing produces a
calibrated probability today.

**Training capacity.** Training runs on one consumer graphics card, shared with a desktop. Rented
capacity is scripted but unfunded.

## What to add

| Add | First step | Done when |
|---|---|---|
| An evaluation scenario | Choose one area and period. Hold out a set of vessels whose AIS is deliberately hidden from the system, so the right answer is known | One command prints a score for the full pipeline, and the score is recorded with a date |
| An AIS coverage estimate | From the recordings, measure how often a vessel known to be present is heard | Every "unmatched" count is reported beside the expected number of missed receptions |
| The learned matcher, version 0 | Train the contrastive matcher in the design on co-occurring radar and AIS pairs from the recordings | It beats the proximity baseline on the evaluation scenario, or the result says why not |
| A better detector | Train longer on rented capacity; add the near-shore cases | The score is reported against the public leaderboard, with the gap stated |
| A releasable training set | Identify radar data with a licence that permits release, or label self-collected scenes using AIS as the label | A detector exists with weights that can be published |
| Cameras and hydrophones as matcher inputs | Define what a camera or hydrophone detection contributes: position, bearing, time, a signature | One additional sensor type changes a match score in the evaluation |
| Calibration | Hold out matched pairs and measure how often a stated 80% is right | A reliability curve is published |
| Radio-frequency and text | Decide whether these stay in the thesis. If so, find one public source for each | Either a source service exists, or the documents stop claiming six sensor types |

## The honest risk

The matcher may not beat simple proximity on the data that one harbour produces. That would be a
finding worth publishing, but the bid's claim rests on it. The evaluation scenario comes first
so that the answer, whichever it is, is known early.
