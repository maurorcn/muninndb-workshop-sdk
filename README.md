# MuninnDB SDK for Workshop

This SDK provides MuninnDB, a cognitive memory database for AI agents, as a
persistent service inside a workshop: the single-binary daemon `muninn` with
REST, gRPC, MBP, MCP and web UI endpoints, plus its CLI. Data under
`~/.muninn` is persisted on the host to keep memories, vaults and settings
across workshop updates.

---

## Reference workshop

A minimal workshop that also exposes REST, the web UI and MCP on the host:

```yaml
# workshop.yaml
name: dev
base: ubuntu@24.04
sdks:
  - name: muninndb
    channel: latest/stable
  - name: system
    plugs:
      muninn-api:
        interface: tunnel
        endpoint: localhost:8475
      muninn-ui:
        interface: tunnel
        endpoint: localhost:8476
      muninn-mcp:
        interface: tunnel
        endpoint: localhost:8750
```

The same-named `system` plugs auto-connect to the SDK tunnel slots: REST at
`http://localhost:8475`, the web UI at `http://localhost:8476`, and MCP at
`http://localhost:8750/mcp`. Add `muninn-grpc` (`localhost:8477`) and
`muninn-mbp` (`localhost:8474`) the same way for those protocols.

---

## Channels

Only channels with a published revision can be used in a workshop definition; the reference workshop above uses `latest/stable`. Check the current state with `sdk info muninndb`.

| Channel | Version | Build | Base | Rev | Size |
|---|---|---|---|---|---|
| `latest/stable` | 0.13.0 | 2026-12-17 | ubuntu@24.04 | 1 (amd64), 4 (arm64) | 50.50MB (amd64), 47.98MB (arm64) |
| `latest/candidate` | - | - | - | - | - |
| `latest/beta` | - | - | - | - | - |
| `latest/edge` | 0.13.0 | 2026-12-17 | ubuntu@24.04 | 1 (amd64), 4 (arm64) | 50.50MB (amd64), 47.98MB (arm64) |

---

## Using the SDK

### Prerequisites, project layout

1. Workshop 0.9.8 or later on an LXD container workshop. Built for
   `ubuntu@24.04` on `amd64` and `arm64`.
2. No credentials: the bundled local embedder works offline with no API key.

### Store and recall a memory

Once the workshop is ready:

```bash
workshop exec dev -- bash -lc 'muninn remember --concept "payment incident" --content "We switched to idempotency keys after the double-charge incident in Q3" --tags payments'

workshop exec dev -- bash -lc 'curl -fsS -X POST http://127.0.0.1:8475/api/activate -H "Content-Type: application/json" -d "{\"context\":[\"payment retry logic\"],\"max_results\":5}"'
```

The web UI is at `http://127.0.0.1:8476` inside the workshop
(`http://localhost:8476` with the `muninn-ui` plug). First run creates the
`root` account with the default password `password`; change it. Memories and
settings under `~/.muninn` persist across workshop updates.

### Connect an AI agent

Inside the workshop, point an MCP client at `http://127.0.0.1:8750/mcp`;
`muninn mcp` bridges a stdio-only client to that endpoint.

---

## Plugs (resources this SDK consumes)

### `data`

- Interface: `mount`
- Workshop target: `/home/workshop/.muninn`
- Purpose: keeps the database (`data/`), the MCP token and the daemon
  settings across workshop updates. Auto-connects to the system mount slot.

---

## Slots (resources this SDK provides)

### `muninn-api`

- Interface: `tunnel`
- Endpoint: `127.0.0.1:8475`
- Purpose: REST API and admin endpoints. Add a same-named plug under
  `system` with endpoint `localhost:8475` to reach it from the host; it
  auto-connects.

### `muninn-ui`

- Interface: `tunnel`
- Endpoint: `127.0.0.1:8476`
- Purpose: web dashboard. Add a same-named `system` plug with endpoint
  `localhost:8476`.

### `muninn-mcp`

- Interface: `tunnel`
- Endpoint: `127.0.0.1:8750`
- Purpose: MCP endpoint at `/mcp`. Add a same-named `system` plug with
  endpoint `localhost:8750`.

### `muninn-grpc`

- Interface: `tunnel`
- Endpoint: `127.0.0.1:8477`
- Purpose: gRPC API. Add a same-named `system` plug with endpoint
  `localhost:8477`.

### `muninn-mbp`

- Interface: `tunnel`
- Endpoint: `127.0.0.1:8474`
- Purpose: the MBP binary protocol. Add a same-named `system` plug with
  endpoint `localhost:8474`.

---

## Documentation and guidance

- [MuninnDB documentation](https://muninndb.com/docs)
- [MuninnDB repository](https://github.com/scrypster/muninndb)
- [Self-hosting guide](https://github.com/scrypster/muninndb/blob/develop/docs/self-hosting.md)
- [Workshop SDK documentation](https://ubuntu.com/workshop/docs/)

---

## Community and support

- [Upstream issues](https://github.com/scrypster/muninndb/issues)
- Please review our [Code of Conduct](https://ubuntu.com/community/ethos/code-of-conduct) before participating.

---

## Contributions

All contributions, including code, documentation updates, and issue reports,
are welcome! Open issues or pull requests on the [official repository](https://github.com/scrypster/muninndb).

---

## License and copyright

Copyright 2026 maurorcn.

The SDK definition, hooks, tests and documentation in this repository are
licensed under GPL-3.0-only; see [LICENSE](LICENSE). The agent skills under
`.commandcode/skills/` are GPL-3.0-only, (c) Canonical Ltd. The SDK installs
MuninnDB, which is (c) MJ Bonanno and distributed under the Business Source
License 1.1 (BSL 1.1); see the
[upstream LICENSE](https://github.com/scrypster/muninndb/blob/develop/LICENSE).
