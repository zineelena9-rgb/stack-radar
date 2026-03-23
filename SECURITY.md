# Security Policy

## What This Plugin Does

Stack Radar is a **read-only** Claude Code plugin. It:

1. **Reads** your dependency files (`package.json`, `requirements.txt`, etc.) to identify your tech stack
2. **Searches** public APIs (npm registry, PyPI, GitHub) using **package names only**
3. **Outputs** recommendations as text in your Claude Code session

## What This Plugin Does NOT Do

- Does **not execute any code** — contains zero scripts, binaries, or shell commands
- Does **not write or modify any files** — purely read and recommend
- Does **not send your source code anywhere** — only public package names are searched
- Does **not require API keys or credentials** — all data sources are free and unauthenticated
- Does **not install any dependencies** — zero `node_modules`, zero `pip install`
- Does **not include hooks or MCP servers** — no background processes, no intercepted tool calls
- Does **not collect telemetry or analytics** — zero tracking, zero phone-home

## External API Calls

The plugin instructs Claude to query these **public, read-only** endpoints:

| API | URL Pattern | Data Sent |
|-----|-------------|-----------|
| npm downloads | `api.npmjs.org/downloads/point/last-month/{pkg}` | Package name only |
| npms.io | `api.npms.io/v2/package/{pkg}` | Package name only |
| PyPI stats | `pypistats.org/api/packages/{pkg}/recent` | Package name only |
| GitHub (public) | `api.github.com/repos/{owner}/{repo}` | Repo owner/name only |
| OSV.dev (Google) | `api.osv.dev/v1/querybatch` | Package name + version only |
| Bundlephobia | `bundlephobia.com/api/size?package={pkg}` | Package name only |

No authentication tokens are used. No source code is transmitted.

## Audit This Plugin

The entire plugin is human-readable markdown. You can audit every file in under 15 minutes:

```
skills/stack-radar/SKILL.md          — Main instructions (~400 lines)
skills/stack-radar/references/*.md   — Static reference data
```

## Reporting Vulnerabilities

If you discover a security issue, please open a GitHub issue or contact the maintainer directly.
