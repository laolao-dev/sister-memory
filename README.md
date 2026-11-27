# Sister Memory

Minimal local-first SQLite memory store and stdio MCP server for coding agents, built on Node.js built-in `node:sqlite` and `@modelcontextprotocol/sdk`.

**Status:** Experimental, not maintained

## Why

Coding agents lose durable project preferences, decisions, and recurring facts across sessions unless they are written to a persistent local store. Cloud-hosted memory services add external network dependencies and privacy surface area for local coding workflows. Sister Memory isolates a small stdio-only MCP server (`src/server.mjs`) backed by a single local SQLite file (`src/store.mjs`) supporting namespaced storage, hybrid full-text/substring recall, superseding history, and soft deletion.

## Quickstart

Requires Node.js 24+ (minimum `22.13` for built-in `node:sqlite`). From the repository root:

```sh
npm ci --ignore-scripts
npm test
node src/server.mjs --stdio
```

To connect from an MCP client, launch `node /absolute/path/to/src/server.mjs --stdio` and set `SISTER_MEMORY_DB` to a dedicated SQLite file path (defaults to `data/sister-memory.sqlite` inside the checkout). Exposed MCP tools: `remember`, `recall`, `memory_context`, `list_memories`, `forget_memory`, and `memory_status`.

## Findings

Verification checks recorded in [VALIDATION.md](VALIDATION.md): `npm test` runs `5/5` passing Node test cases (`test/store.test.mjs`, `test/mcp.test.mjs`), covering a live stdio MCP client/server `remember` → `recall` round trip on a temporary SQLite database, normalized content deduplication, CJK substring and tag search, superseding record history, and idempotent soft deletion.

## Limitations

- **Manual MCP calls only:** Contains only the standalone SQLite store and stdio MCP server; automatic cross-app session capture, hooks, browser collectors, and HTTP/dashboard endpoints are not included (`--http` is explicitly rejected).
- **Plain-text local storage & soft delete:** Supplied text is stored unencrypted in SQLite, and `forget_memory` marks rows `deleted` without scrubbing underlying SQLite pages or WAL files—do not store secrets, tokens, or credentials.
- **Unmaintained experimental module:** Published as a static `v0.1.0` core (`package-lock.json` is not actively updated).

## License

Licensed under [MIT](LICENSE) (see [THIRD_PARTY.md](THIRD_PARTY.md)).
