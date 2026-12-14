# Negency AI Visibility — MCP Server

Run Negency's free AI-visibility gate check from inside Muse. The connector drives the same public check the website runs at https://www.negency.com/en/audit/.

## Endpoint

`https://mcp.negency.com/mcp` — Streamable HTTP (MCP). No API key, no account.

## What the free check does — and does not do

It checks the given domain's own website against six technical-readiness gates (AI crawler access, server-side rendering, basic reachability, consistent entity identity, contact & trust, answerable content) and returns each gate's pass/fail plus suggestions. It does **not** measure how often AI engines mention the brand, promises no rankings, and gives no total score.

## Tools

- `run_free_screening(domain, work_email, language="en")` — runs the check. The full Basic Readiness Report is emailed to `work_email` (free), exactly as on the website. A call usually finishes in under a minute (worst case ~2.5 minutes).
- `get_service_pricing()` — returns the published service prices (free screening ¥0, technical check ¥199, flagship report ¥999, named monitoring ¥99/year, attribution diagnosis ¥19,800).

## Limits

At most 5 **new** screenings per hour across all users (the website's own limit); results are cached per domain for 1 hour, so re-checks within the hour are free and instant. One screening runs at a time.

## Links

- Website: https://www.negency.com
- Privacy: https://www.negency.com/en/privacy
- Terms: https://www.negency.com/en/terms
- Support: contact@negency.com

This repository holds only the documentation and the MCP registry entry (`server.json`). The server implementation is not public.

## Related

- Open standard & reference implementation: https://github.com/ieyer/ai-visibility-standard
- A2A worker adapter: https://github.com/ieyer/a2a-worker-adapter
