# Getting started

There are three ways in, in order of effort. Each stands alone.

| Path | You need | Time |
|---|---|---|
| [1. Look at the live system](#1-look-at-the-live-system) | A browser | Five minutes |
| [2. Run the workspace on your own machine](#2-run-the-workspace-on-your-own-machine) | Node.js; any operating system | Ten minutes |
| [3. Run the whole stack](#3-run-the-whole-stack) | Linux, a C compiler, Node.js 22.18 or later | Half an hour |

The commands below are taken from each repository's README, which is the authority if the two
ever disagree. The full stack in path 3 was written from those READMEs and was not run end to
end as one sequence when this page was written (2026-12-01).

## 1. Look at the live system

Open [vic.planetar.ca](https://vic.planetar.ca). It shows live vessel traffic round Victoria,
British Columbia.

Things to try:

1. **Pick a vessel.** The channel list on the left has one channel per vessel. Select one. The
   conversation shows its reports, and the map shows where it is.
2. **Open the Entities tab** in the right-hand pane. This is the resolved record for the vessel,
   as held by the entity graph.
3. **Open the Flow tab.** Each moving dot is one real message travelling from a source, through
   the bus, to a consumer. Click one to see the chain of messages that led to it.
4. **Press `Ctrl + Shift + /`** for the keyboard shortcuts.

The feed depends on community-run receivers and is sometimes thin. If the map looks quiet, the
positions shown are the last known ones.

Then open [orca.planetar.ca](https://orca.planetar.ca), a smaller application built on the same
bus. [Applications](docs/apps.md) explains both.

## 2. Run the workspace on your own machine

This runs the analyst workspace with no other service. Without a bus to connect to, its bridge
runs in a mock mode: it echoes what you post and invents some chat traffic, so you can explore
the interface. There will be no vessels on the map.

```sh
git clone https://github.com/planetarx/planetar-ui.git
cd planetar-ui
npm install
npm run dev
```

Open <http://localhost:5190>.

The Entities and Flow tabs need the entity graph, which this path does not start. For those, and
for vessels, go on to path 3.

## 3. Run the whole stack

This starts a bus, a source, the entity graph and the workspace on one Linux machine, with a
synthetic fleet of vessels round Victoria. Nothing here needs an account or an API key.

The broker runs only on Linux. Use four terminals, one per service, and start them in this order.

**Terminal 1: the bus**

```sh
git clone https://github.com/planetarx/planetar-broker.git
cd planetar-broker
make
./planetar-broker
```

It listens on ports 12001 (publish), 12002 (subscribe) and 12003 (UDP), and writes its log to
`./wal/`. If another Planetar broker is already running on the machine, do not start a second on
the same ports; see the note at the end.

**Terminal 2: a source**

```sh
git clone https://github.com/planetarx/planetar-ais.git
cd planetar-ais
npm install
npm start
```

With no API key set, this publishes a synthetic fleet. Each vessel gets a channel, and positions
go out on `vessel.ais.position`.

**Terminal 3: the entity graph**

```sh
git clone https://github.com/planetarx/planetar-ontology.git
cd planetar-ontology
npm start
```

This needs Node.js 22.18 or later and has no packages to install. It subscribes to the bus,
stores entities in a SQLite file in the current directory, and serves its API on port 4000.

Check it:

```sh
curl http://127.0.0.1:4000/health
```

The reply gives the number of entities and observations. The entity count should rise as the
fleet reports.

**Terminal 4: the workspace**

```sh
git clone https://github.com/planetarx/planetar-ui.git
cd planetar-ui
npm install
npm run dev
```

Open <http://localhost:5190>. The bridge finds the broker within a couple of seconds. Vessel
channels appear in the channel list, the map fills, and the Entities and Flow tabs now work,
because the workspace looks for the entity graph on port 4000 by default.

### What you have running

```
planetar-ais ──▶ planetar-broker ──▶ planetar-ontology ──▶ back onto the bus
                        │                    │
                        └──▶ bridge ──▶ browser ◀──┘ (REST and WebSocket)
```

[Architecture](ARCHITECTURE.md) explains each part, and follows one message through all of them.

### Where to go from here

| To | Do this |
|---|---|
| Use real ship positions | Get a key from aisstream.io and run `planetar-ais` with `npm run start:aisstream`. See its [page](docs/repos/planetar-ais.md) |
| Add aircraft | Run [`planetar-adsb`](docs/repos/planetar-adsb.md): `npm install && npm start` |
| Add satellite radar, cameras or hydrophones | See [`planetar-sat`](docs/repos/planetar-sat.md), [`planetar-eo`](docs/repos/planetar-eo.md) and [`planetar-acoustic`](docs/repos/planetar-acoustic.md). These are Python services with heavier dependencies |
| Write your own source | Publish envelopes to port 12001. The format and framing are in [Architecture: the wire contract](ARCHITECTURE.md#the-wire-contract). The simplest example to copy is `planetar-adsb` |
| Write your own application | Follow the pattern in [Applications](docs/apps.md#how-an-application-is-built) |
| Try the wider platform | [`planetar-platform`](docs/repos/planetar-platform.md) runs on its own: `npm run boot:edge` |

### If something does not work

| Symptom | Likely cause |
|---|---|
| The broker does not build | It needs Linux. It will not build on macOS or Windows |
| A source exits or logs connection errors | The broker is not running, or is on different ports |
| The map is empty but chat works | No source is running |
| The Entities and Flow tabs are empty | The entity graph is not running on port 4000 |
| A consumer receives nothing and reports no error | It subscribed to a topic nobody publishes. Check the topic against what the publisher sends |
| `npm start` fails in `planetar-ontology` with a syntax error | Node.js is older than 22.18 |

### A second broker on one machine

If a Planetar broker is already running, give the new one its own ports, socket and log
directory so the two do not collide:

```sh
PORT_BASE=12101 SHM_PATH=/tmp/pb-b.sock WAL_DIR=/tmp/wal-b ./planetar-broker
```

Each service then needs to be pointed at the new ports through its own environment variables,
which its README lists.
