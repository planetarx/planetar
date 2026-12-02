# planetar-sap

**An independent open source ERP, built one piece at a time.**

| | |
|---|---|
| Availability | Private repository |
| Part of the system | Beyond maritime |
| State recorded | 2026-11-10 |

## What it is

The long-term goal is an enterprise resource planning system covering the business functions that the large commercial suites cover: finance, sales, purchasing, inventory, production, maintenance and HR.

So far there is research and one working piece: a ledger in SQLite that loads journal entries, invoice lines and cost lines and reconciles them against control totals, and a read-only AI agent that answers questions such as "why did margins drop last quarter?". The agent has a fixed set of tools, filters names out of what it sends to the model, and has every figure in its answer checked in code.

The project is not affiliated with, endorsed by or compatible with SAP SE. "SAP" is a trademark of SAP SE and appears in the repository's name only to describe the goal.

## State

As recorded on 2026-11-10.

- The ledger and the margin agent are built, with a test suite that makes no model calls.
- Measured on 2026-11-10 with a real model: 12 of 24 evaluation runs passed. One group of failures was traced to a defect in the judge; three scenarios are genuine failures of the agent. All data in the evaluation is made up, so the result says nothing about real books.

## Running it

```sh
npm test
npm run cli -- load <dir>
npm run cli -- reconcile 2026-Q3
```

## Worth knowing

- TypeScript on Node 22.18 or later, no dependencies. GPLv3.
- Built under clean-room rules: no vendor trial, licence or sandbox; no vendor source code; no copying of vendor table names or documentation wording. Specifications come from public standards, law and textbooks.

[All repositories](README.md) · [Architecture](../../ARCHITECTURE.md) · [Roadmap](../../ROADMAP.md)
