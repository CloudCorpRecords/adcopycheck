# adcopycheck

Japanese ad-copy checker: scores sentences for bodily-effect claims under Japan's pharma ad law. adcopycheck is a local forwarding client for the hosted MCP service at iikae-cho.com: it answers `tools/list` on your own machine from the captured tool definitions and forwards every call to the service, returning the answers exactly as they come back.

## The tools

- **`check_ad_expression`** — Checks Japanese advertising sentences for cosmetics, health foods or hair-growth products and scores how strongly each sentence reads as asserting a bodily effect (a common issue under Japan's Pharmaceutical and Medical Device Act / 薬機法). Required: `text`.
- **`scan_affiliate_articles`** — For a Japanese cosmetics / health product name, finds up to 6 affiliate or review articles that introduce the product via web search, and flags sentences that may assert bodily effects (薬機法 risk). Required: `product`.

## Install and run

As an MCP server via npm:

```bash
npx -y @reneturcios/adcopycheck mcp
```

MCP client configuration:

```json
{
  "mcpServers": {
    "adcopycheck": {
      "command": "npx",
      "args": ["-y", "@reneturcios/adcopycheck", "mcp"]
    }
  }
}
```

As a container:

```bash
docker run -i ghcr.io/cloudcorprecords/adcopycheck
docker run --rm ghcr.io/cloudcorprecords/adcopycheck check_ad_expression '<json-args>'
```

## CLI

One binary serves both the command line and the MCP server. Each tool is a subcommand taking a single JSON string with that tool's arguments:

```bash
adcopycheck check_ad_expression '{"text":"test text"}'
adcopycheck scan_affiliate_articles '{"product":"test product"}'
adcopycheck --version
```

Exit codes: `0` when the forwarded call succeeds, `1` when the upstream result is an error, and `2` for usage problems such as an unknown subcommand or a malformed JSON argument.

## Configuration

- `UPSTREAM_BASE_URL` — Overrides the upstream endpoint. The default is the pinned hosted endpoint, `https://iikae-cho.com/mcp`. (The override variable is a reconstruction added by this rebuild.)

The upstream registry record declares no headers on its remote, so adcopycheck sends no authentication header of any kind — the calls are keyless.

Upstream failures — a JSON-RPC error from the service, a non-2xx response, an unreadable body, or a request that fails outright — are reported to the caller as an error result whose text starts with `adcopycheck error:`.

## How forwarding works

The first forwarded call opens a session: an `initialize` request (protocol version `2025-03-26`), followed by a `notifications/initialized` notification, then the `tools/call` itself. If the service answers the initialize request with an `Mcp-Session-Id` header, that value is carried on every later request, and the open session is reused for the rest of the process. Replies are accepted either as plain JSON or as server-sent events. Successful results pass through verbatim, including any `isError` flag and any extra fields the service includes. The kept captured surface is 2 tools.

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
