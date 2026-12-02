# Planetar documentation

Start with the [project README](../README.md) if you have not read it. These pages go deeper.

| Page | What it covers |
|---|---|
| [Getting started](../GETTING-STARTED.md) | Three ways in: look at the live system, run the workspace on your own machine, run the whole stack |
| [Architecture](../ARCHITECTURE.md) | How the system fits together: the five layers, the wire contract, where the learned model sits, and how it is deployed |
| [Philosophy](philosophy.md) | The principles the project is built on, and what each one means in practice |
| [Applications](apps.md) | What you can see and use today: the analyst workspace, the whale tracker, and the pattern for building another |
| [How identity is resolved today](identity-resolution.md) | What the entity graph does to decide two observations are the same thing, and the faults in it |
| [What the bus guarantees](bus-guarantees.md) | Ordering, the log, delivery on each transport, and what a client cannot rely on |
| [Bus topics](topics.md) | Every topic, who publishes it and who consumes it, and the mismatches that shows |
| [Data sources](data-sources.md) | Every external source and the terms it comes with |
| [Repositories](repos/README.md) | One page for each public repository: what it is, its state, how to run it |
| [Roadmap](../ROADMAP.md) | Where the project is going |
| [What is missing](gaps/README.md) | A critical review of the system and what should be added, in seven areas |
| [Proposals](proposals/README.md) | How to add the first few things: eight drafts, none yet approved |
| [The first bid](../ch13/README.md) | The filed IDEaS Challenge 13 proposal and the evidence behind it |

Every statement of status in these pages carries a date. The code repositories move faster than
this documentation, so each repository's own README is the authority on its current state.
