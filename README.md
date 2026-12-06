# routesolve

Optimise delivery routes across vehicles with time windows, capacities and road times. routesolve is a local forwarding client for the hosted MCP service at routing.kindoflost.com: it answers `tools/list` on your own machine from the captured tool definitions and forwards every call to the service, returning the answers exactly as they come back.

## The tools

- **`list_route_examples`** — List the built-in example routing problems.
- **`get_route_example`** — Return the full input of one example, in exactly the shape optimize_routes accepts. Required: `name`.
- **`optimize_routes`** — Plan routes for one or more vehicles from one depot and return, per vehicle, the stop order with arrival times and load so far, plus stops that could not be served, totals, Google Maps links and warnings.
- **`check_request`** — Say in plain words what the user wants (e.g. Required: `description`.
- **`get_route_result`** — Fetch the result of an optimize_routes job that returned status 'running'. Required: `job_id`.

## Install and run

As an MCP server via npm:

```bash
npx -y @reneturcios/routesolve mcp
```

MCP client configuration:

```json
{
  "mcpServers": {
    "routesolve": {
      "command": "npx",
      "args": ["-y", "@reneturcios/routesolve", "mcp"]
    }
  }
}
```

As a container:

```bash
docker run -i ghcr.io/cloudcorprecords/routesolve
docker run --rm ghcr.io/cloudcorprecords/routesolve list_route_examples '<json-args>'
```

## CLI

One binary serves both the command line and the MCP server. Each tool is a subcommand taking a single JSON string with that tool's arguments:

```bash
routesolve list_route_examples '{}'
routesolve get_route_example '{"name":"test name"}'
routesolve --version
```

Exit codes: `0` when the forwarded call succeeds, `1` when the upstream result is an error, and `2` for usage problems such as an unknown subcommand or a malformed JSON argument.

## Configuration

- `ROUTESOLVE_MCP_URL` — Overrides the upstream endpoint. The default is the pinned hosted endpoint, `https://routing.kindoflost.com/mcp`. (The override variable is a reconstruction added by this rebuild.)

The upstream registry record declares no headers on its remote, so routesolve sends no authentication header of any kind — the calls are keyless.

Upstream failures — a JSON-RPC error from the service, a non-2xx response, an unreadable body, or a request that fails outright — are reported to the caller as an error result whose text starts with `routesolve error:`.

## How forwarding works

The first forwarded call opens a session: an `initialize` request (protocol version `2025-03-26`), followed by a `notifications/initialized` notification, then the `tools/call` itself. If the service answers the initialize request with an `Mcp-Session-Id` header, that value is carried on every later request, and the open session is reused for the rest of the process. Replies are accepted either as plain JSON or as server-sent events. Successful results pass through verbatim, including any `isError` flag and any extra fields the service includes. The full captured surface is 5 tools.

## Development

```bash
npm install
npm run build   # tsc -> dist/ (dist/cli.js is the bin)
npm test        # tsx --test test/*.test.ts — stubbed upstream, no network
npm run dev     # run the CLI from source
```

The test suite checks the served tool list against the captured fixture, exercises the session handshake and its reuse, asserts that no `Authorization` header is sent under any environment, and verifies that arguments go upstream untouched and results come back untouched.

## License

MIT — see `LICENSE`. Copyright (c) 2026 Rene Turcios.
