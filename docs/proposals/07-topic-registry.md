# Proposal 7: a checked topic registry

[Proposals](README.md) · answers [the contracts review](../gaps/07-contracts-and-platform.md)

## The problem

A topic is a string typed into source code. Publish to one name and subscribe to a slightly
different one, and nothing fails: the consumer just receives nothing. A hand-built
[list of topics](../topics.md) found nine mismatches on its first pass, including a camera
stream the workspace never shows and a stream the entity graph waits for that nothing sends.

## The proposal

One file that declares every topic, and a tool that compares the file with the code.

### The file

A `topics.json` in `planetar-registry`, which is already meant to be the single definition of
the data model. One entry per topic:

| Field | Example |
|---|---|
| `topic` | `vessel.ais.position` |
| `schema` | `vessel.ais.Position.v1` |
| `publishers` | `["planetar-ais"]` |
| `consumers` | `["planetar-ui", "planetar-ui-orca", "planetar-ontology"]` |
| `simulated` | `false` |
| `status` | `live`, `reserved` or `retired` |
| `attribution` | the credit required, if the data is third-party |
| `description` | one line |

Patterns such as `chat.<server>.<channel>` are entries too, with the placeholders named.

### The tool

A script with no dependencies that is given a checkout of each repository. It finds topic
strings the same way the hand-built list did, and reports:

- a topic used in code and absent from the file;
- a topic in the file that no code uses;
- a `live` topic with a publisher and no consumer, or the reverse;
- a service publishing a topic it is not listed for;
- a topic outside `sim.` published by something marked as a simulator.

It also regenerates the documentation page, so the page can never drift from the file.

## Steps

1. Write the file from the existing list. Mark the nine mismatches with a decision each: fix,
   reserve or retire.
2. Write the tool. Run it by hand.
3. Add it to the workflow in each repository, checking that repository against the file.
4. Add the `schema` for each payload from the registry's existing type definitions, starting
   with the AIS position, whose payload is already specified in a document.

## Done when

- Adding a topic to a service without declaring it fails that service's checks.
- The topics page is generated, not written.

## Not in the first version

- Checking payloads at run time.
- Having the broker reject undeclared topics. That may be wanted later, and it changes the
  broker's character from a pipe to a gatekeeper.

## Open questions

- **Topics built at run time.** A search cannot see a topic assembled from parts. Should
  services declare their topics in a small manifest of their own, which the tool reads instead
  of searching?
- **Who owns the file?** Every service depends on it, so a change to it is a change to a shared
  contract.
- **The nine mismatches.** Several are product decisions, not bugs. Should cameras appear on the
  map? Should aircraft be entities?
