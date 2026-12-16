# Contributing

Thanks for helping improve Negency AI Visibility.

## What this repository is

This repository contains the documentation and the MCP registry entry
(`server.json`) for a hosted, remote MCP server
(`https://mcp.negency.com/mcp`, Streamable HTTP). The server implementation
is not public and does not live here: there is no source code, package, or
test suite in this repo, and nothing to build or install locally.

That shapes what contributions look like here — documentation, registry
metadata, and well-reported feedback from real use. The open-source
outcome-measurement methodology (metrics, samplers, `STANDARD.md`) lives in
the sister repository,
[ai-visibility-standard](https://github.com/ieyer/ai-visibility-standard);
please send contributions of that kind there instead.

## Ways to contribute

- **Bug reports.** If connecting fails, a tool errors or times out, a gate
  result looks wrong, or the report email never arrives, open an issue with:
  - your MCP client and its version (e.g. Claude Code, Cursor, VS Code);
  - the tool you called (`run_free_screening` or `get_service_pricing`)
    and the exact error message or unexpected result;
  - the domain you checked, if you are comfortable sharing it publicly —
    a comparable public domain that reproduces the problem is just as good;
  - the date, time, and time zone of the attempt (screenings are rate
    limited and cached per domain, so timing matters when reproducing);
  - what you expected to happen instead.
- **Gate-result disagreements.** If a gate passes or fails in a way you
  believe is incorrect, say which gate, what the check reported, and what
  evidence on the site contradicts it (for example, the relevant
  `robots.txt` rule or page markup). Concrete evidence is what lets a
  maintainer reproduce and fix it.
- **Documentation fixes.** Corrections and clarifications to `README.md`
  are welcome, including setup instructions for MCP clients that are not
  covered yet. Only add client configuration you have actually tested, and
  say in the pull request which client and version you tested it with.
- **Translations.** README translations are welcome as `README.<lang>.md`
  (for example `README.zh.md`). Keep tool names, parameters, and the
  endpoint URL untranslated.
- **Registry metadata.** Suggestions for `server.json` (for example, a
  clearer `description`) are welcome. Changes to the registry `name`,
  `version`, or remote endpoint affect how clients discover the server, so
  please open an issue to discuss those before sending a pull request.

## Ground rules

- **No invented numbers or claims.** This service checks website readiness
  gates; it does not measure how often AI engines mention a brand, promise
  rankings, or produce a blended score. Documentation must not claim
  otherwise, and examples must come from real runs (redacted as needed),
  not invented output.
- **Protect private data.** Never post your work email, anyone else's
  email address, credentials, or the contents of a report email in an
  issue or pull request. Don't submit internal, staging, or unreleased
  domains for screening, and don't include them in reports here.
- **Keep pull requests small and focused** — one fix or one addition per
  pull request, with a short description of what changed and why. For
  documentation changes, check that links work and that any JSON you edit
  is still valid JSON. There is no test suite to run in this repository.
- **Security issues** should not be reported in a public issue. Email
  contact@negency.com instead.

## Questions

Open an issue, or email contact@negency.com.
