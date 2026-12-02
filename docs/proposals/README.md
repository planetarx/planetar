# Proposals

The [review](../gaps/README.md) says what is missing. These pages say how to add the first few
things: specific enough to start work from, short enough to argue with.

Each proposal is a draft written on 2026-12-01. None is approved, none is started, and each ends
with the questions that have to be answered before it is.

| # | Proposal | Answers review item | Size |
|---|---|---|---|
| 1 | [An evaluation scenario for dark-vessel detection](01-evaluation-scenario.md) | A fixed evaluation with ground truth | Days |
| 2 | [Tests on every push](02-tests-on-push.md) | Automated testing in all repositories | Days |
| 3 | [Watching the live sites](03-watching-the-live-sites.md) | Monitoring and alerting | Hours |
| 4 | Access control at the edge | Authentication at the bridge and the graph API | Days. Drafted privately, since it concerns the running system |
| 5 | [One command for the whole stack](05-one-command-stack.md) | A first run for newcomers, on any operating system | A week |
| 6 | [One envelope library per language](06-envelope-libraries.md) | The wire format re-implemented by hand | A week |
| 7 | [A checked topic registry](07-topic-registry.md) | Silent empty feeds | Days |
| 8 | [A dark-vessel scenario that plays on demand](08-demo-scenario.md) | The demo does not show the thesis | A week or two |

Sizes are rough guesses for one person and have not been tested against anything.

## Suggested order

3, then 2, then 1. Watching the live sites protects the one live obligation and takes hours.
Tests on push make every later change safer. The evaluation scenario is the first step of the
research itself, and proposal 8 reuses its data.

Proposals 5, 6 and 7 belong together: the stack needs the libraries, and the registry checks
both.

## Writing a proposal

State the problem with a link to the evidence, what will be built first and what will not, how
to tell it is done, and what is still undecided. When a proposal is accepted, turn its steps
into issues in the repositories concerned and say so at the top of the page.
