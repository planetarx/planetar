# Proposal 3: watching the live sites

[Proposals](README.md) · answers [the operations review](../gaps/03-operations.md)

## The problem

Two filed bids send evaluators to the live demo. Nothing tells anyone when it is down. The
entity graph was once down for months without being noticed, because the pages still loaded.

## The proposal

A scheduled check that runs somewhere other than the server and complains when something is
wrong. It needs no change to any service.

## What to check

| Check | How | Fails when |
|---|---|---|
| The project page loads | Request `https://planetar.ca` | Not a 200, or the link to the demo is missing from the page |
| The demo loads | Request `https://vic.planetar.ca` | Not a 200 |
| The whale tracker loads | Request `https://orca.planetar.ca` | Not a 200 |
| The entity graph is alive | Request `https://vic.planetar.ca/api/health` | Not a 200, or the status is not ok |
| The graph is still ingesting | Compare the observation count in the health reply with the previous run | No increase over a period longer than the feed's normal quiet spell |
| The bridge accepts connections | Open a WebSocket to `/ws` and subscribe to one topic | The connection fails |
| The certificate is not about to expire | Read the expiry date | Fewer than 14 days left |

The fifth check is the one that would have caught the long outage and the one that
distinguishes a stopped feed from a quiet harbour. It needs a threshold chosen from the
recordings: how long does the feed normally go without a single position?

## Where to run it

The simplest place is a scheduled workflow in the `planetar-site` repository. It costs nothing,
it is outside the server, and a failed run sends an e-mail to the repository's owner by default.

Its limits: scheduled workflows can start late by many minutes, and GitHub disables them in a
repository with no activity for 60 days. That is acceptable for a first version and should be
written beside the workflow.

## Steps

1. Write the checks as one shell script in `planetar-site/deploy/`, runnable by hand.
2. Add a workflow that runs it every 15 minutes.
3. Store the last observation count between runs, in the workflow's cache or as an artifact.
4. Break something on purpose on the development machine and confirm the script notices.
5. Decide where failures go besides e-mail.

## Done when

- Stopping the entity graph on a test machine produces a failed run.
- A week has passed with no false alarm.

## Not in the first version

- Metrics, dashboards or history.
- Checks from inside the server: process memory, disk space, log size. These matter and come
  next.
- Paging at night.

## Open questions

- **Who is told, and how?** E-mail is the default. A message to a phone is better for something
  two bids depend on.
- **What is the normal quiet spell of the AIS feed?** Measure it from the recordings before
  choosing the threshold.
- **Should the check publish a status page?** A public page that says "all up" is reassuring to
  an evaluator, and one that says "down" is the opposite.
