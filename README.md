# Proven Lab

A lab for building with coding agents on a platform that already works. Proven Lab gives agents (Claude Code, Codex, Cursor, or any agent that reads a link) a runbook, guides, commands, starter templates and exact references, so they build on WordPress's core APIs, WP-CLI and the Cloud AI API instead of rebuilding users, permissions, content and search from scratch.

Use it at **[proven-lab.com](https://proven-lab.com)**. This repository is everything agents use: open to read, run and improve.

## Use it

Nothing to install. Write your request and add the link:

```text
Build a booking app for my yoga studio.
Use Proven Lab: https://proven-lab.com
```

Your agent reads the runbook, asks what you want to do (try an idea quickly, build it properly, or change a site you already have), and only then what that path needs.

Optional: connect the MCP server for faster lookups and the commands as prompts.

```bash
claude mcp add --transport http provenlab https://proven-lab.com/mcp
```

Codex: `codex mcp add provenlab --url https://proven-lab.com/mcp`. Cursor, VS Code and others: a remote MCP server named `provenlab` with that URL.

## What's in it

| Path | What |
|---|---|
| `content/AGENTS.md` | The runbook agents follow, from the first question to production |
| `content/blueprints/` | One guide per step: prototype, setup choice, existing projects, Local, cloud hosting, GitHub, Classic and custom apps, design, AI, WP-CLI, quality checks, deployment |
| `content/commands/` | The commands: `start`, `prototype`, `plan`, `git-connect`, `check`, `explain`, `ship` |
| `content/templates/` | Verified starter files: the app plugin, a block child theme, a deploy workflow, a verify script, a headless client |
| `content/kit/` | Files for a project: `AGENTS.md`, `CLAUDE.md`, MCP configs and a skill |
| `packages/mcp-server/` | The MCP server (stdio and streamable HTTP) and the REST mirror of its tools |
| `scripts/ingest/`, `corpus/` | The docs pipeline and its committed snapshot |
| `scripts/build/` | Builds `dist/`: `llms.txt`, `AGENTS.md`, guides, the kit, OpenAPI and tool schemas |

## How the docs are built

```
sources ──► ingest ──► corpus/ ──► build ──► dist/ ──► MCP server · REST API · OpenAPI · tool schemas · llms.txt
```

| Source | How it's pulled |
|---|---|
| WordPress core PHP APIs (functions, classes, methods, hooks) | The release tarball, docblocks extracted statically with `scripts/php/extract.php` (tokenizer only, never runs WordPress) |
| WP-CLI commands | The WP-CLI release, checksum verified, then `wp cli cmd-dump` |
| WordPress developer handbooks | developer.wordpress.org REST API |
| WP Engine docs and the Cloud AI API | The published OpenAPI spec and the developer docs, via their sitemap |
| Runbook, guides, commands, templates | Written by hand in `content/`, names checked against the corpus |

## Develop

```bash
npm install
npm test               # build dist/ + tests: data integrity, guide code, MCP tools and prompts
npm run sync           # refresh the docs snapshot (needs network and PHP), then commit corpus/
npm run mcp            # MCP server over stdio
npm run mcp:http       # /mcp (streamable HTTP) and /api/<tool>
```

One version for everything (`package.json`), recorded in `CHANGELOG.md` at each release.

## Roadmap

- A scheduled job that refreshes the docs snapshot
- Publish `@provenlab/mcp` to npm
- Hooks and methods per WordPress version, with diffs between versions
- More guides (WooCommerce, multisite, auth flows)
