# planetar-site

**The public project page at planetar.ca.**

| | |
|---|---|
| Repository | <https://github.com/planetarx/planetar-site> |
| Part of the system | 5. Applications |
| State recorded | 2026-11-02 |

## What it is

One static page with no build step. It explains the project and links to the live demo and the whale tracker. The repository also holds the web server configuration for all three sites.

## State

As recorded on 2026-11-02; the repository's own README is the authority.

- Live at [planetar.ca](https://planetar.ca).

## Running it

```sh
python3 -m http.server 7090 --bind 127.0.0.1
```

## Worth knowing

- Both filed bids send evaluators to planetar.ca, so the link to the live demo stays prominent and the page stays up.

## Read next

- [Server configuration](https://github.com/planetarx/planetar-site/blob/main/deploy/planetar.nginx)

[All repositories](README.md) · [Architecture](../../ARCHITECTURE.md)
