# CLAUDE.md

This file provides guidance to Claude Code (claude.ai/code) when working with code in this repository.

> **Read the workspace-level `../../CLAUDE.md` first, if present.** (It exists on the author's local `planetarx/` checkout; a fresh cloud clone of this repo alone won't have it.) It is the authoritative source for the broader `planetarx/` workspace: the canonical code spine (external repos `planetar-broker`, `zmesg`, `planetar-ui`, `planetar-ais`, `planetar-sat/-eo/-acoustic`, `planetar-ontology`, `planetar-registry`, `doibio`), the load-bearing proposal facts, the v1 (`zdefence/`) relationship, and the working norms (word budgets, provenance-over-polish, conservative benchmark claims, patent framing, absolute dates). Everything below is **specific to the `ch13/` directory of the `planetar/` git repo** and does not repeat that file.

## What this directory is

`ch13/` holds the complete record of the **IDEaS CFP6 Challenge 13, Component 1a** submission. It was the whole `planetar/` repo until 2026-12-01, when the repo root became the public information and docs repo for Planetar (see `../CLAUDE.md`) and every bid file moved here with its layout intact. Paths in this file are relative to `ch13/`. It contains **only Markdown** — no source code, no build system, no tests, no package manager. Working here means editing prose against hard character caps and keeping every claim traceable.

Commit in the `planetar/` repo (the parent of this directory); the `planetarx/` workspace above it is *not* a git repo.

Non-Markdown odds and ends: the two `CP6-*_ProposalSummary.pdf` filed-summary archives (root) and `docs/pitch-deck.html`.

## Current state: SUBMITTED (post-submission posture)

**The bid was first submitted 2026-05-30 (CP6-132296) and then REPLACED 2026-06-01 with a revised version, DIP ref `CP6-132484` (TRL 2→3, $157,924) — the replacement is the authoritative, evaluated submission.** `docs/submission-record.md` is the authoritative current-state file — read it before assuming what is or isn't done. Both filed-summary PDFs are archived in the repo root.

Consequences for any work now:
- There is no README in this directory's old sense: the pre-submission dashboard (2026-05-28, "the bus is the product") is archived at `docs/archive/README-pre-submission-2026-05-28.md`, and `README.md` here is a short index. `docs/submission-record.md` is the current-state file.
- The submitted content lives frozen in `submission/` fields 01–28. Don't silently "improve" submitted text as if it were still a draft — the artifact is filed.
- `docs/external-reader-briefing.md` and `docs/requirements.md` predate the 2026-05-30 re-center and carry the bus-first framing and pre-submission dates; each has a "Historical" banner. Don't copy their framing. `docs/archive/` holds superseded files (old README, the 2026-05-19 demo bring-up handoff).
- The one live obligation: **planetar.ca must stay up and evaluator-drivable** (cited in the synopsis, overview, MC-1, PRC-4). Evaluation runs ~3–6 months.

The repo is public: names of people, budgets and contact lists go in `planetar-private`, never here.

## The three-layer document pipeline (the thing to understand)

Content flows through three representations. Editing the wrong layer is the most common mistake.

1. **Workspace thinking docs** — `01-CHALLENGE.md` … `08-OPEN-QUESTIONS.md`, `MOAT-STRATEGY.md`. The rubric, strategy, 5-layer architecture, datasets, references, timeline, and the open-question/audit log (Q1–Q13). Reasoning lives here.
2. **`proposal/`** — the 9 scored narrative *drafts* (`MC-1`, `MC-2`, `PRC-1`…`PRC-7`). Authoring format: a `## Draft` body plus a `## Char-count budget` section. This is where you edit prose.
3. **`submission/`** — paste-ready DIP portal files (01–28), one per wizard form field **in portal order**. Each has a `--- PASTE THIS BELOW ---` / `--- END PASTE ---` block, a `LOCAL CHAR COUNT:`, and **blank lines stripped**. Derived from `proposal/`. `submission/README.md` is the field-by-field portal map.

`submission/` is downstream of `proposal/`. A change to scored content means: edit the `proposal/` draft → re-strip → update the matching `submission/NN-*.md` paste block → re-check the count. Files `20`–`28` (work plan, milestones, financials, location, glossary, references, certifications) exist only in `submission/` (later wizard steps, no `proposal/` source).

## The thesis re-center (2026-05-30) — SSOT

`docs/recenter-learned-fusion.md` is the **single source of truth all narratives must match.** The thesis is a **learned cross-modal fusion model** (self-supervised on AIS-on co-occurrence to re-identify dark/AIS-off vessels across AIS, SAR, EO, acoustic, RF, text). The nanosecond bus is **enabling infrastructure, not the thesis** — keep bus internals (CRC32 WAL, lock-free CAS, p99/TCP latency numbers) out of the *scored* narratives; they belong in the `03-ARCHITECTURE.md` appendix. The deleted `submission/*-v2.md` files were the old bus-first framing — don't resurrect that framing.

`docs/cfp6-alignment-matrix.md` is the clause-by-clause traceability source for `MC-2_alignment.md` and `PRC-6_desired_outcomes.md`; keep all three consistent.

## The character-count protocol (this repo's "build")

There is nothing to compile; the equivalent discipline is staying under DIP's hard caps. **Blank lines between paragraphs count toward the cap** — paste blocks separate paragraphs with a single newline. Caps: Project Synopsis **2,000**, scored narratives & Project Overview **3,000**.

- Count characters (not words) between the markers:
  ```sh
  awk '/--- PASTE THIS BELOW ---/{f=1;next}/--- END PASTE ---/{f=0}f' submission/13-prc1-st-merit.md \
    | python3 -c 'import sys; print(len(sys.stdin.buffer.read().decode("utf-8").rstrip("\n")))'
  ```
  Don't swap in `head -c -1 | wc -m`: BSD `head` on macOS rejects `-c -1` and the pipeline prints `0`, and `wc -m` counts bytes when the locale isn't a valid UTF-8 one (every em-dash then counts 3). Loop over `submission/*.md` to check all fields. Where a file has a `**LOCAL CHAR COUNT:**` header line, it must match DIP's counter within ±2 (not every file carries one — e.g. `03-project-synopsis.md` doesn't). Two filed headers disagree with their paste blocks as measured 2026-12-01 — `12-mc2-alignment.md` says 2793 (block is 2,782) and `17-prc5-gba-plus.md` says 2894 (block is 2,912); both are under cap, so re-count rather than trust a header.
- The Project Synopsis is the field to watch (2,000 cap; the filed paste block measures 1,858 characters, 1,870 bytes). Don't add blank lines back.
- Smart-quote / em-dash auto-conversion in DIP can push a file over cap — replace `" " ' ' — –` with ASCII `" ' -` if DIP disagrees with the local count.
- Markdown→plaintext stripping (bold/italic/headings/workspace meta) before pasting is documented step-by-step in `docs/pre-submission-checklist.md` (T-3).

## Operating playbooks

- `docs/SUBMISSION-RUNBOOK.md` — top-to-bottom submission walkthrough (T-8 … T+4) + post-submission archive.
- `docs/pre-submission-checklist.md` — day-of protocol, char-strip steps, Q9/Q10/Q13 sanity-checks.
- `docs/built-services-inventory.md` — audit map: every "built" claim → repo path + `wc -l`. Use this to verify a claim before repeating it.
- `docs/benchmark-2026-04-27.md` / `docs/compute-estimate.md` — the measured-latency and $18K-compute backing.

## Gotchas

- On the author's local machine, `submission/.#25-glossary.md` may appear as an Emacs lock symlink (dangling) — ignore; don't commit or "fix" it.
- Repos the bid cites are frozen at tag `submission-2026-05-30` (commit hashes in `docs/submission-record.md`). If you re-verify a claim against external code, use that tag, not `HEAD` — and the tags are **not** in the `planetarx/` sibling clones (re-rooted with squashed history on 2026-06-10); they are on the `github.com/sness23/<repo>` copies, so fetch from there.
