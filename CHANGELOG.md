# Changelog

All notable changes to this project will be documented in this file.

The format is based on [Keep a Changelog](https://keepachangelog.com/en/1.1.0/),
and this project adheres to [Semantic Versioning](https://semver.org/spec/v2.0.0.html)
where a version number is published. This repository holds the documentation
and MCP registry entry for a hosted service; the server implementation is not
public. No version number or release date is stated in the README, so the
initial entry below is dated `UNKNOWN` rather than guessed.

## [Unreleased]

### Added

- This changelog.

## [Initial documented release] - UNKNOWN

### Added

- **Free, no-signup MCP server** (Model Context Protocol, Streamable HTTP) at
  `https://mcp.negency.com/mcp` — no API key, no account. It runs Negency's
  AI-visibility gate check on any brand website: AI crawler access,
  server-side rendering, reachability, entity consistency, contact & trust,
  answerable content — pass/fail per gate, with concrete fixes.
- **Tool `run_free_screening(domain, work_email, language="en")`** — six-gate
  check; the full Basic Readiness Report is emailed free, same as the website
  check at https://www.negency.com/en/audit/; usually under a minute.
- **Tool `get_service_pricing()`** — published prices, no sales call required.
- **Client setup documentation** — Claude Code
  (`claude mcp add --transport http negency-ai-visibility https://mcp.negency.com/mcp`)
  and Cursor / VS Code / any MCP client via `mcp.json`.
- **`server.json`** — MCP registry entry. This repository holds the
  documentation and registry entry only; the server implementation is not
  public.
- **Documented limits** — max 5 new screenings/hour across all users (the
  website's own limit); results cached per domain for 1 hour, so re-checks
  are instant; one screening at a time.
- **Documented scope limits (on purpose)** — the server checks website
  readiness gates only. It does not claim to measure how often AI engines
  mention a brand, promises no rankings, and gives no blended score. Outcome
  measurement methodology is open-sourced separately:
  https://github.com/ieyer/ai-visibility-standard
- Links: website https://www.negency.com · methodology
  https://github.com/ieyer/ai-visibility-standard · privacy / terms
  https://www.negency.com/en/privacy · https://www.negency.com/en/terms ·
  support contact@negency.com.
