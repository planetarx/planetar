# 4. Developer experience

[Back to the review](README.md)

Planetar is easy to read and hard to run. Each service is small and clear. Getting several of
them working together on a new machine depends on knowledge that is in the founder's head and
private notes.

## What exists

- Small services with one job each, most with no dependencies.
- A README in every repository and a guidance file in most.
- As of 2026-12-01, a [getting started](../../GETTING-STARTED.md) page and a page per repository.

## What is missing

**A tested first run.** The getting-started steps were assembled from the READMEs and have not
been run on a clean machine.

**A way to run it off Linux.** The broker uses Linux-only system calls. On macOS or Windows
there is no bus. One private repository contains a small stand-in broker for development; it is
not available to anyone else.

**One command for the stack.** Starting the system means four terminals and knowing the order.

**Client libraries.** To publish a message, a developer copies an encoder out of an existing
service. There is no package to install in any language.

**Published design documents.** Ten of the 16 public repositories refer to design documents
in a private notebook, and twelve contain paths into the founder's home directory. A reader
follows a reference and finds nothing.

**Main branches that hold the work.** The fusion model is on a feature branch, and its `main`
has documents only. The learned-detector hookup in the radar service is on a branch. One
repository has had uncommitted changes with a failing test since June 2026.

**Releases.** No repository has a version number that means anything, a tag, or a change log.
The tags the first bid cites are in older copies of the repositories, not the current ones.

**Clean repositories.** A built binary and a test-results file are tracked in git and show as
modified after every build. One repository's linter fails with seven known errors.

**API documentation.** The entity graph and the catalogue list their endpoints in a README.
There is no machine-readable description and no examples of responses.

**Sample data.** A newcomer who wants to see radar, camera or hydrophone detections has to obtain
credentials and wait for a satellite pass.

## What to add

| Add | First step | Done when |
|---|---|---|
| A verified first run | Run the getting-started page on a clean Linux machine and fix what breaks | The page states the date it was last run, and a workflow re-runs it |
| A portable broker for development | Publish the stand-in broker, or add a portable event loop to the real one | The stack starts on macOS |
| One command for the stack | A compose file, or a script that starts the four services in order | `git clone` plus one command gives a map with vessels |
| Client libraries | Extract the envelope encoder from the Node services into one package, and from the Python services into another | New services import it; nothing copies offsets by hand |
| The design documents | Move the canonical data model, the entity graph design and the flow-trace design into the repositories they describe | No public file refers to a path outside its repository |
| Merge the branches | Merge the detector and the radar hookup to `main`, or state on `main` where the work is | The default branch of every repository shows its real state |
| Releases | Tag each repository now. Adopt a version scheme and a change log | The docs can say "works with version X" |
| Repository hygiene | Stop tracking the binary and the test results. Fix or scope the seven lint errors | A fresh clone builds and lints clean |
| API descriptions | An OpenAPI file for the entity graph and the catalogue | A client can be generated from it |
| A recorded dataset | Publish a short capture of bus traffic from all four sensor types, and a tool to replay it | A newcomer sees every sensor type without any account |

## The replay tool is worth more than it looks

A recording of real bus traffic, replayed at speed, serves the newcomer, the test suite, the
evaluation scenario in the [fusion model](01-fusion-model.md) page and the load test in
[operations](03-operations.md). The broker's log already holds the data.
