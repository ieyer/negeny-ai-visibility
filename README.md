# Negency AI Visibility — free MCP server: is your brand visible to AI?

[![License: MIT](https://img.shields.io/github/license/ieyer/negeny-ai-visibility)](LICENSE)
[![MCP](https://img.shields.io/badge/MCP-streamable--http-blue.svg)](https://modelcontextprotocol.io/)
[![No API key](https://img.shields.io/badge/API%20key-none%20required-brightgreen.svg)](#add-it-in-30-seconds)
[![Free](https://img.shields.io/badge/price-free-yellow.svg)](#what-you-get)

**Ask your AI assistant: "Is example.com visible to AI engines?" — and get a real answer, not a guess.**

A free [Model Context Protocol](https://modelcontextprotocol.io/) server that runs Negency's AI-visibility gate check on any brand website: AI crawler access, server-side rendering, reachability, entity consistency, contact & trust, answerable content. Pass/fail per gate, with concrete fixes.

Endpoint: `https://mcp.negency.com/mcp` (Streamable HTTP).

> **No account, no API key — but an email is required for the screening.**
> There is no sign-up and no key to create. The screening tool
> (`run_free_screening`) does require a `work_email` argument, because the
> full Basic Readiness Report is delivered by email to that address.
> `get_service_pricing()` takes no arguments and needs no email.
> The tool returns a summary in your chat; the full Basic Readiness
> Report is delivered by email.
>
> **How your email is used, and how long it is kept:** the address you pass
> is used to send you the report. See the [privacy policy](https://www.negency.com/en/privacy) for
> retention and deletion details.
>
> Don't submit internal or unreleased domains: the server fetches the site
> you name, like a browser would.
>
> Note on the name: the repository and registry entry keep the
> historical spelling `negeny-ai-visibility`; the service and endpoint
> are Negency (`mcp.negency.com`).

## Add it in 30 seconds

Remote server, Streamable HTTP only (no SSE fallback), no auth headers.
Any MCP client that supports remote Streamable HTTP servers works.

**Claude Code**
```bash
claude mcp add --transport http negency-ai-visibility https://mcp.negency.com/mcp
```

**Cursor** (`.cursor/mcp.json` or Settings → MCP)
```json
{
  "mcpServers": {
    "negency-ai-visibility": { "url": "https://mcp.negency.com/mcp" }
  }
}
```

**VS Code** (`.vscode/mcp.json` — note: top-level key is `servers`, not `mcpServers`)
```json
{
  "servers": {
    "negency-ai-visibility": {
      "type": "http",
      "url": "https://mcp.negency.com/mcp"
    }
  }
}
```


**Verify:** ask your assistant to list the server's tools. You should see
`run_free_screening` and `get_service_pricing`. If the list is empty, the
client likely doesn't support remote Streamable HTTP — check the transport
setting and the config key for your client before anything else.

Then ask: *"Run the Negency AI visibility check on example.com and email
the report to me@mycompany.com."*

## What you get

- `run_free_screening(domain, work_email, language="en")` — six-gate
  readiness check (AI crawler access, server-side rendering, reachability,
  entity consistency, contact & trust, answerable content), pass/fail per
  gate with concrete fixes. The full Basic Readiness Report is emailed
  free, same as [the website](https://www.negency.com/en/audit/).
  Usually under a minute; if your client has a short tool timeout, raise
  it before the first run.
  - `domain`: bare domain, e.g. `example.com`.
    Use the bare domain without scheme or path.
  - `work_email`: where the full report is sent (see the email note at the
    top). Use an address you can receive mail at.
  - `language`: defaults to `"en"`. Other language codes may be supported; `en` is the default.
- `get_service_pricing()` — published prices, no sales call required, no
  email needed. Ask: *"What does Negency charge?"*

### Example output


The result covers the six gates in this shape — schematic
only, not real data:

```text
Domain: <domain>
1. AI crawler access      <PASS|FAIL> — <finding / concrete fix>
2. Server-side rendering  <PASS|FAIL> — <finding / concrete fix>
3. Reachability           <PASS|FAIL> — <finding / concrete fix>
4. Entity consistency     <PASS|FAIL> — <finding / concrete fix>
5. Contact & trust        <PASS|FAIL> — <finding / concrete fix>
6. Answerable content     <PASS|FAIL> — <finding / concrete fix>
Full Basic Readiness Report: emailed to <work_email>
```

## What it does not do (on purpose)

It checks your website's readiness gates. It does **not** claim to measure
how often AI engines mention your brand, promises no rankings, and gives
no blended score. Outcome measurement methodology is open-sourced
separately: [ai-visibility-standard](https://github.com/ieyer/ai-visibility-standard).

## How it works (MCP details)

- Transport: Streamable HTTP at `https://mcp.negency.com/mcp`; no API key,
  no OAuth, no custom headers.
- Side effects: `run_free_screening` fetches the domain you submit and
  emails a report to the address you give — it is not read-only.
  `get_service_pricing` is read-only.
- This repo holds the documentation and MCP registry entry
  (`server.json`); the server implementation is not public.

## Limits

- Max 5 **new** screenings per hour **across all users** (the website's
  own limit) — this is a shared quota, not a per-user one, so it can be
  exhausted by other people's runs.
- Results are cached per domain for 1 hour, so re-checks of a recently
  screened domain are instant. 
- One screening runs at a time.
- **If the hourly limit is reached:** wait and retry later.

## Troubleshooting

- **Tools don't appear:** your client may not support remote Streamable
  HTTP, or the config key is wrong for that client (VS Code uses
  `servers`, Cursor uses `mcpServers` — see the install section).
- **Timeout on first run:** a fresh screening usually takes under a
  minute; raise the client's tool timeout and retry — the retry is
  likely served from the 1-hour cache.
- **Limit reached:** see [Limits](#limits); wait and retry later.
- **No report email:** check spam, then retry.
- **Still stuck:** contact@negency.com.
  
## Links

- Website: https://www.negency.com
- Methodology: https://github.com/ieyer/ai-visibility-standard
- Privacy / Terms: https://www.negency.com/en/privacy · https://www.negency.com/en/terms
- Support: contact@negency.com
- License: see [LICENSE](LICENSE) in this repository.
  
If the free check saved you a manual audit, a ⭐ star is appreciated.
