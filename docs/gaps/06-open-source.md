# 6. Open source readiness

[Back to the review](README.md)

Planetar is open source in licence. It is not yet open source in practice: the code can be read,
but a stranger cannot easily contribute, ask a question, or judge whether to depend on it.

## What exists

- A GPLv3 licence file in every public code repository, and Apache-2.0 for the wire format.
- A clear position: no dual licence, no contributor agreement, revenue from services.
- Public repositories with real history.

## What is missing

Counted across the 16 public code repositories on 2026-12-01: none has a contributing guide, a
code of conduct, a security policy or a change log.

**A way in for contributors.** No guide says how to propose a change, what tests to run, or
what will be accepted.

**Somewhere to ask.** There is no forum, chat or mailing list, and no statement that issues are
welcome.

**Issues that reflect the plan.** The plans are in documents. A visitor to a repository sees no
open issues and cannot tell what is being worked on or where help is wanted.

**Design documents in public.** Covered in [developer experience](04-developer-experience.md):
the documents that explain the central designs are in a private notebook.

**A licence for the documentation.** This repository holds documents and carries no licence, so
by default nobody may reuse them.

**Licence compatibility, written down.** The GPL has consequences for anyone who wants to build
a proprietary application on the bus. The Apache licence on the wire format is the answer, but no
page explains what a third party may and may not do.

**Third-party notices.** Data sources carry obligations: a credit for aircraft data, the terms
of the AIS provider, the terms of the webcams, the licence of the radar benchmark. They are
now collected on the [data sources](../data-sources.md) page, which shows that several have no
recorded terms at all.

**Signs of life.** Commits are by one person. There is no roadmap in the form outsiders expect,
no release notes, no blog, no talk, no paper.

**A reason to adopt.** Nothing compares Planetar with the alternatives a buyer would consider,
open or closed, or says who it is for today.

**A governance statement.** Who decides what goes in, and what happens to the project if the
company stops?

## What to add

| Add | First step | Done when |
|---|---|---|
| A contributing guide | One shared guide in this repository, linked from each repository | A stranger knows how to send a change |
| A code of conduct and a security policy | Adopt a standard code of conduct. Write the security policy from [trust and access](02-trust-and-access.md) | Both are present in every repository |
| Issues from the plans | Turn the items in this review and the roadmap into issues in the repositories they concern, labelled for difficulty | The plan is visible where the code is |
| A place to ask | Enable discussions on this repository | A question has somewhere to go |
| A licence for the docs | Choose a Creative Commons licence for this repository | The documents can be reused with credit |
| A licensing guide | One page: what the GPL covers, what the Apache-licensed wire format permits, how to build a separate application | A company can decide without a lawyer's first call |
| A data-sources page | List every external source, its licence, its required credit, and what it forbids | The obligations are in one place |
| Change logs and releases | Covered in [developer experience](04-developer-experience.md) | A reader can see what changed |
| A written comparison | An honest page on where Planetar fits beside the open and closed alternatives, including where it is behind | A buyer can place it |
| A paper or a talk | Write up one result. The convergence result in the distributed bus work is the nearest to ready | Planetar is cited somewhere outside itself |
| A governance statement | A short page: who maintains it, how decisions are made, what the company commits to | The question has an answer |

## Sequence

Publishing the design documents and opening issues comes before inviting anyone. An invitation
to contribute to a project whose plans and designs cannot be seen wastes the visitor's time.
