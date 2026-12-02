# planetar-govern

**AI governance: government requirements as versioned controls, checked against registered AI systems.**

| | |
|---|---|
| Availability | Local only, not yet published |
| Part of the system | Beyond maritime |
| State recorded | 2026-11-06 |

## What it is

The second domain built on Planetar's ideas. It takes the Government of Canada's public register of AI systems and assesses each system against the government's own requirements, with every finding traceable to the text of the requirement and the evidence that was read.

Each requirement is a versioned, machine-checkable control that cites its source, and the source text is pinned by hash. Each assessment gives one of five results: met, partially met, not met, not applicable, or unable to determine. Assessments are appended, never overwritten. When the text of a requirement changes, the tool works out which controls changed and which systems must be reassessed.

It is the build behind a bid to Innovative Solutions Canada, described in the public `planetar-grants` repository.

## State

As recorded on 2026-11-06.

- Built: ingest of the register with provenance; a baseline set of 11 controls; the assessment engine; 32 clause-level controls for section 6 of the Directive on Automated Decision-Making, assessed from published Algorithmic Impact Assessments; detection of amendments.
- Not built: controls for the Policy on Service and Digital, the reviewer workflow, calibrated confidence scores.
- 30 tests.

## Running it

```sh
uv venv --python 3.11 .venv && uv pip install --python .venv/bin/python -e ".[dev]"
.venv/bin/pytest -q
.venv/bin/planetar-govern fetch
.venv/bin/planetar-govern assess data/register/<file>.csv
```

## Worth knowing

- Python 3.11, standard library only. GPLv3.
- A "not met" on a disclosure control means a register entry is blank. It does not mean a department broke a rule.
- Publication waits on the founder's approval.

[All repositories](README.md) · [Architecture](../../ARCHITECTURE.md) · [Roadmap](../../ROADMAP.md)
