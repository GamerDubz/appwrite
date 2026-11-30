---
name: appwrite-contribute
description: Follow Appwrite contribution process and coding bar. Use before opening a PR, picking a branch name, or when an agent drafted code that a human must review against AGENTS.md and CONTRIBUTING.md. Covers issue assignment, Hacktoberfest labels, branch TYPE-ISSUE_ID-DESCRIPTION, and quality expectations.
---

# Contributing to Appwrite

Read [`CONTRIBUTING.md`](../../CONTRIBUTING.md) and [`AGENTS.md`](../../AGENTS.md). Using AI does not lower the bar: the PR author owns the change and must review agent output against those standards.

## Process (required)

1. Prefer issues labeled [good first issue](https://github.com/search?q=org%3Aappwrite+is%3Aopen+type%3Aissue+label%3A%22good+first+issue%22&type=issues) or [help wanted](https://github.com/search?q=org%3Aappwrite+is%3Aopen+type%3Aissue+label%3A%22help+wanted%22&type=issues).
2. Ask to be assigned: comment on the issue **and** open a Discord thread in the maintainers channel with the link.
3. Do **not** submit unsolicited PRs. Open a GitHub issue first; large features may need an [RFC](https://github.com/appwrite/rfc). PRs without context may be closed without review.
4. Hacktoberfest: only issues labeled `hacktoberfest` are accepted for that event.

## Branch and PR

Branch from the default branch (`main`) as `TYPE-ISSUE_ID-DESCRIPTION`, for example `feat-548-submit-a-pull-request-section`.

`TYPE` is one of: `feat`, `doc`, `cicd`, `fix`, `refactor`.

Every PR needs a clear commit message describing the change. Wait for a core developer review.

## Coding bar

- Follow [`AGENTS.md`](../../AGENTS.md) for architecture, HTTP actions, reuse, conventions, collections, and tests.
- Console work: [`apps/console/AGENTS.md`](../../apps/console/AGENTS.md).
- Format with Pint (`composer format` / `composer format <file>`). Prefer targeted lint/analyze over whole-repo `composer analyze`.
- Never hardcode credentials; use `_APP_*` env vars.
- Code of Conduct: [appwrite/.github CODE_OF_CONDUCT](https://github.com/appwrite/.github/blob/main/CODE_OF_CONDUCT.md).

## Agent skills in this repo

This repository ships an agent-skills marketplace (`.agents/plugins/marketplace.json`) with Codex (`.codex-plugin/`) and Claude Code (`.claude-plugin/`) manifests, skills under `skills/`, and the hosted MCP server in `.mcp.json`. Those skills teach agents to change **this** codebase; language SDK skills for Appwrite *apps* still come from [appwrite/skills](https://github.com/appwrite/skills) and the official agent plugins.

## Security

Report vulnerabilities via [`SECURITY.md`](../../SECURITY.md). Do not open a public issue for security reports.
