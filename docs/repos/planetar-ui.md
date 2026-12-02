# planetar-ui

**The analyst workspace: channels, a map, the entity graph and message tracing.**

| | |
|---|---|
| Repository | <https://github.com/planetarx/planetar-ui> |
| Part of the system | 5. Applications |
| State recorded | 2026-11-23 |

## What it is

A four-pane interface in the style of a team chat application. Operations appear as servers and each vessel or sensor feed as a channel. Beside the channels are a live map, an entity inspector fed by `planetar-ontology`, and a Flow view that draws the live data-flow graph and traces any message back through the messages that caused it.

A small bridge process connects the browser to the bus over a WebSocket.

## State

As recorded on 2026-11-23; the repository's own README is the authority.

- Built and live at [vic.planetar.ca](https://vic.planetar.ca).

## Running it

```sh
npm run dev      # interface, bridge and a synthetic feed together
npm run build
npm test         # Playwright
npm run lint
```

## Worth knowing

- React 19, Vite and TypeScript.
- The WebSocket and graph addresses are fixed at build time through `VITE_WS_URL` and `VITE_ONTOLOGY_URL`.
- The repository's README is still the build tool's template. The real documentation is in `docs/`.

## Read next

- [Flow and trace design](https://github.com/planetarx/planetar-ui/blob/main/docs/FLOW-TRACE.md)

[All repositories](README.md) · [Architecture](../architecture.md)
