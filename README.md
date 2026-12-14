# Negency AI Visibility — free MCP server: is your brand visible to AI?

[![MCP](https://img.shields.io/badge/MCP-streamable--http-blue.svg)](https://modelcontextprotocol.io/)
[![No API key](https://img.shields.io/badge/API%20key-none%20required-brightgreen.svg)](#add-it-in-30-seconds)
[![Free](https://img.shields.io/badge/price-free-yellow.svg)](#what-you-get)

**Ask your AI assistant: "Is example.com visible to AI engines?" — and get a real answer, not a guess.**

A free, no-signup [Model Context Protocol](https://modelcontextprotocol.io/) server that runs Negency's AI-visibility gate check on any brand website: AI crawler access, server-side rendering, reachability, entity consistency, contact & trust, answerable content. Pass/fail per gate, with concrete fixes.

Endpoint: `https://mcp.negency.com/mcp` (Streamable HTTP). No API key, no account.

## Add it in 30 seconds

**Claude Code**
```bash
claude mcp add --transport http negency-ai-visibility https://mcp.negency.com/mcp
```

**Cursor / VS Code / any MCP client** (`mcp.json`)
```json
{
  "mcpServers": {
    "negency-ai-visibility": {
      "url": "https://mcp.negency.com/mcp"
    }
  }
}
```

Then ask: *"Run the Negency AI visibility check on yourdomain.com"*

## What you get

- `run_free_screening(domain, work_email, language="en")` — six-gate check; the full Basic Readiness Report is emailed free, same as [the website](https://www.negency.com/en/audit/). Usually under a minute.
- `get_service_pricing()` — published prices, no sales call required.

## What it does not do (on purpose)

It checks your website's readiness gates. It does **not** claim to measure how often AI engines mention your brand, promises no rankings, and gives no blended score. Outcome measurement methodology is open-sourced separately: [ai-visibility-standard](https://github.com/ieyer/ai-visibility-standard).

## Limits

Max 5 new screenings/hour across all users (the website's own limit); results cached per domain for 1 hour, so re-checks are instant. One screening at a time.

## Links

- Website: https://www.negency.com
- Methodology: https://github.com/ieyer/ai-visibility-standard
- Privacy / Terms: https://www.negency.com/en/privacy · https://www.negency.com/en/terms
- Support: contact@negency.com

This repo holds the documentation and MCP registry entry (`server.json`); the server implementation is not public. If the free check saved you a manual audit, a ⭐ star is appreciated.
