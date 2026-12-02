# Proposal 2: tests on every push

[Proposals](README.md) · answers [the operations review](../gaps/03-operations.md)

## The problem

None of the 16 public code repositories runs its tests when code is pushed. The tests exist and
are run by hand.

## The proposal

One workflow file per repository that runs the command the repository already documents. No new
tests, no new tooling. GitHub's hosted runners are free for public repositories.

## The commands

Taken from each repository's documentation. "Stack" decides which template applies.

| Repository | Stack | Command | Notes |
|---|---|---|---|
| `planetar-broker` | C on Linux | `make && make test` | Also `make debug` for the sanitizer build |
| `planetar-disruptor` | C on Linux | `make -C phase0 && make -C phase0 test` | The integration test needs a built broker: check that out beside it |
| `planetar-ais` | Node | `npm ci && npm test` | |
| `planetar-adsb` | Node | `npm ci && npm test` | No network needed |
| `planetar-ontology` | Node 22.18+, no packages | `npm test` | |
| `planetar-market` | Node 22.18+, no packages | `npm test` | |
| `planetar-platform` | Node 22.18+, no packages | `npm run conformance && npm run governance && npm run automation && npm run boot:edge && npm run boot:enterprise` | The durability check takes about two minutes; run it too |
| `planetar-registry` | Node | `node demo.mjs && node demo-fusion.mjs` | The demos are the tests |
| `planetar-ui` | Node, browser | `npm ci && npx tsc -b`, then `npm test` | Playwright needs browsers installed. Lint has seven known errors: fix or scope them first, or leave lint out |
| `planetar-ui-orca` | Node, browser | `npm ci && npx tsc -b && npm run test:service` | Its browser tests publish to a live bus: leave them out at first |
| `planetar-sat` | Python | `make install && make test && make lint` | |
| `planetar-eo` | Python | `make install && make test && make lint` | Avoid the heavy optional dependencies |
| `planetar-acoustic` | Python and Node | `make install && make test && make lint`; `cd orcahello && npm test` | |
| `planetar-fusion` | Python | install with `uv`, `git submodule update --init`, `pytest -q` | The tests synthesise their own data. Use the CPU build of PyTorch |
| `planetar-vaults` | Python | `python3 tools/index.py --report data-quality.md` | Fails the job if the index cannot be built |
| `planetar-site` | Static | none | Optionally check links |

## Steps

1. Start with the four that need nothing installed: `planetar-ontology`, `planetar-market`,
   `planetar-platform`, `planetar-registry`.
2. Then the C and plain Node repositories.
3. Then Python.
4. Then the two browser applications, type-check first and browser tests later.
5. Turn on branch protection for `main` once a repository has been green for a week.

Expect some to fail on the first run. A test that passes on the development machine and fails on
a clean runner is a finding, and is the reason to do this.

## Done when

- Every repository shows a passing or failing mark on its latest commit.
- A pull request cannot be merged with failing tests.

## Not in the first version

- Coverage measurement.
- Building or publishing container images. [Proposal 5](05-one-command-stack.md) adds that to
  the same workflows.
- Tests that need a live bus or a provider key.

## Open questions

- **Two repositories keep their real work off `main`.** Should the workflow run on the feature
  branches, or should those be merged first?
- **Private repositories** have limited free minutes. Which of them need this?
- **Should the workflow be one shared file** called from each repository, or a copy in each?
  Copies are simpler; a shared file is one place to change.
