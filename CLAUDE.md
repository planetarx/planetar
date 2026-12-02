# CLAUDE.md

This file provides guidance to Claude Code (claude.ai/code) when working with code in this repository.

> **Read the workspace-level `../CLAUDE.md` first, if present.** (It exists on the author's local `planetarx/` checkout; a fresh clone of this repo alone won't have it.) It maps every `planetar-*` repo, the shared bus contract, process ownership and the working norms. This file covers only this repo.

## What this repo is

`planetar/` (GitHub `planetarx/planetar`, **public**, default branch `main`) is the **information and docs repo for Planetar**: the place a newcomer lands to learn what Planetar is, where it stands and where it is going. It holds Markdown only — no code, no build, no tests. The parent `planetarx/` directory is not a git repo; commit here.

Until 2026-12-01 this repo was only the IDEaS Challenge 13 proposal workspace. All of that moved, layout intact, into `ch13/`.

## Layout

- `README.md` — the front door: what Planetar is, status, live sites, the code repos by layer.
- `GETTING-STARTED.md` — three ways in (live sites, the workspace alone, the full stack on Linux). Its commands and ports are copied from the sibling repos' READMEs; re-check them there when those change. The full-stack steps were not run end to end when written (2026-12-01).
- `ARCHITECTURE.md` — the five layers, a walk through one message, the wire contract, the platform, deployment. `docs/architecture.md` is a stub kept so older links still land.
- `ROADMAP.md` — future plans across the whole Planetar line of work.
- `docs/identity-resolution.md` — the entity graph's matching rules as read from `planetar-ontology` at `1a406dd` (2026-12-01), with four behaviours reproduced in memory and the rest read; its AIS-gap table was measured from bb's recordings on 2026-12-01 (re-measure, don't extrapolate). It describes the baseline, not the Challenge 13 model; keep that distinction when editing.
- `docs/bus-guarantees.md` — the broker's delivery contract as read from `planetar-broker` at commit `e7c56ad` (2026-12-01); update the commit and date when re-reading. Nothing in it was measured.
- `docs/topics.md` and `docs/data-sources.md` — built 2026-12-01 by searching the sibling repos' source (topics) and READMEs (terms). Both state how they were built; regenerate, don't hand-edit rows from memory. Rows marked "not recorded" mean no repo states the terms — don't fill them from general knowledge without reading the provider's text.
- `docs/proposals/` — drafts of how to add the first items from the review (2026-12-01). None is approved or started; each ends with open questions. Proposal 4 (access control at the edge) is deliberately not in this public repo. When one is accepted, say so at the top of its page.
- `docs/gaps/` — the critical review of 2026-12-01: what is weak or missing, in seven areas, with a top-ten table in its README. Findings came from reading, not running. When an item is done, mark it on its page with the date and evidence and drop it from the top-ten; a repeat review gets a new dated section. Specific security weaknesses of the live sites do not go in these public pages.
- `docs/` — newcomer documentation: `philosophy.md`, `apps.md`, and `repos/` with one page per sibling repo plus an index. Each repo page is a dated summary of that repo's README; when a repo changes, update its page and the "State recorded" date. Private, local-only and non-repo directories have pages too (since 2026-12-01), listed under "Not public" in `docs/repos/README.md` with an "Availability" row in place of a URL; those pages say what the work is and its state, and never carry names of people, contacts, budgets, customer or partner targets, or competitor analysis. The pages avoid internal host names and unmeasured numbers.
- `ch13/` — the filed IDEaS CFP6 Challenge 13 bid (CP6-132484), under evaluation. **Read `ch13/CLAUDE.md` before touching anything there**: it has the three-layer document pipeline, the character-count protocol and the post-submission rules. Text under `ch13/submission/` is filed; don't "improve" it.

## Rules for the root docs

- **Keep the root small.** A newcomer should see a handful of files. New bid material goes in `ch13/` (or, for other pursuits, in the `planetar-grants` repo), not at the root.
- **`ROADMAP.md` is a summary, not a source.** Each plan's source lives in a sibling repo (listed in the roadmap's last table). When a plan changes, update the source first, then the roadmap row and its "Recorded" date.
- **Every status carries a date**, written absolutely (`2026-12-01`). Re-verify against the source before changing or repeating one.
- **Claim only what was measured**, and never present a plan as a result. The README and roadmap are read by evaluators of two live bids (planetar.ca links here indirectly); don't add performance or funding claims that the bids' records don't support.
- **Two bids, two theses.** Challenge 13 is the learned cross-modal fusion model (the bus is enabling infrastructure). Challenge 14 inverts it: the provenance and compliance layer is the hero. Don't blend them in the root docs.
- **Public repo.** No names of people, budgets, cash position or contact lists; those live in `planetar-private`. Pages about private sibling repos describe the work, not its confidential contents.
- Patent wording, when it comes up: "applicant-named inventor on US Patent 10,936,582" — never ownership phrasing.

## Checks

There is nothing to build. After editing, confirm relative links resolve:

```sh
grep -oE '\]\(([^)#]+)' README.md ROADMAP.md ch13/README.md | sed -E 's/^([^:]+):\]\(/\1 /' | while read f l; do case "$l" in http*) ;; *) [ -e "$(dirname "$f")/$l" ] || echo "broken in $f: $l";; esac; done
```
