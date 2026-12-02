# Proposal 5: one command for the whole stack

[Proposals](README.md) · answers [the developer experience review](../gaps/04-developer-experience.md)

## The problem

Starting Planetar takes four repositories, four terminals, the right order, and Linux. The
[getting started](../../GETTING-STARTED.md) page describes it and has never been run on a clean
machine.

## The proposal

A small public repository, `planetar-stack`, whose only job is to start everything:

```sh
git clone https://github.com/planetarx/planetar-stack.git
cd planetar-stack
docker compose up
```

and then <http://localhost:5190> shows a map with vessels on it. Containers also solve the
Linux-only broker: it runs in a Linux container on any operating system.

## What is in it

| Service | Image built from | Notes |
|---|---|---|
| `broker` | `planetar-broker` | Its ports are published only inside the compose network. The log goes to a named volume |
| `ais` | `planetar-ais` | Synthetic fleet by default. Real data if a key is supplied in an environment file |
| `ontology` | `planetar-ontology` | Database in a named volume |
| `bridge` | `planetar-ui/bridge` | |
| `ui` | `planetar-ui` | Built with the bridge and graph addresses for localhost |
| `adsb`, `sat`, `eo`, `acoustic` | their repositories | Off by default; enabled with a compose profile |

Each image is built by its own repository's workflow, added to [proposal 2](02-tests-on-push.md),
and published to the GitHub container registry.

## A complication to solve first

The broker listens only on the loopback address. The services can be told where the broker is,
but in a compose network each container has its own loopback, so a broker in one container
cannot be reached from another.

Two ways out:

1. **Run all the services in one network namespace**, which compose supports. Nothing in the
   code changes. This is the first version.
2. **Give the broker a setting for its listen address.** Cleaner, and needed for any real
   deployment across machines, but it widens what the broker is exposed to and belongs with the
   access-control work.

## Without containers

For someone who will not install a container runtime, the same repository carries:

- a script that starts the four services in order and stops them together;
- the small stand-in broker that already exists in a private repository, published, for use on
  macOS and Windows. It speaks the same TCP contract and has no log and no shared memory. It
  must be labelled plainly as a development aid.

## Steps

1. Dockerfiles in the five core repositories.
2. The compose file with the shared network namespace.
3. Run it on a clean Linux machine and a clean Mac. Fix what breaks.
4. Rewrite the getting-started page round it, and record the date it was last run.
5. A workflow in `planetar-stack` that brings the stack up and checks the graph's health reply,
   so the first run is tested on every change.

## Done when

- A person with a container runtime and nothing else sees vessels on a map within five minutes
  of cloning.
- A workflow proves that weekly.

## Not in the first version

- Production deployment. This is for trying it and developing on it.
- The learned detector, which needs a model checkpoint that cannot be distributed.

## Open questions

- **A new repository, or a directory in an existing one?** The site repository already holds the
  server configuration.
- **Is the stand-in broker acceptable to publish?** It may give a wrong impression of the real
  one's guarantees.
- **Which base images?** The Python services pull in large machine-learning packages.
