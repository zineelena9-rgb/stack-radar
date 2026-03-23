<p align="center">
  <img src="https://img.shields.io/badge/Claude_Code-Plugin-blueviolet?style=for-the-badge" alt="Claude Code Plugin" />
  <img src="https://img.shields.io/badge/Zero_Config-Ready-brightgreen?style=for-the-badge" alt="Zero Config" />
  <img src="https://img.shields.io/badge/100%25_Markdown-No_Code-blue?style=for-the-badge" alt="100% Markdown" />
  <img src="https://img.shields.io/badge/License-MIT-yellow?style=for-the-badge" alt="MIT License" />
</p>

<h1 align="center">Stack Radar</h1>

<p align="center">
  <strong>Scan your code. Audit your tools. Ship faster.</strong>
</p>

<p align="center">
  A Claude Code plugin that audits BOTH your code dependencies AND your development tools — then recommends exactly what to switch, evaluate, and keep, backed by real data.
</p>

---

## The Problem

You're shipping features, not auditing your toolchain. Meanwhile:
- Your bundler takes 15 seconds when alternatives take 300ms
- Your linter config is 200 lines when a single tool replaces three
- A dependency hasn't been updated in 18 months and has unpatched CVEs
- You're using an AI coding assistant that doesn't edit files directly
- You're manually deploying when a platform does it on git push

You don't have time to research every alternative. **Stack Radar does it for you.**

## How It Works

```
You: "scan my stack"

Stack Radar:
  PART A — Code Dependencies
  1. Scans package.json, pyproject.toml, config files → builds inventory
  2. Scans for security vulnerabilities (CVEs) via OSV.dev
  3. Cross-references 100+ curated tool mappings
  4. Fetches live data (npm downloads, PyPI stats, GitHub activity)

  PART B — Development Tools
  5. Asks about your workflow (AI assistant, design tool, deployment, etc.)
  6. Cross-references 40+ dev tool mappings
  7. Researches latest pricing, features, and adoption trends

  PART C — Combined Report
  8. Delivers unified SWITCH/EVALUATE/KEEP verdicts
  9. Generates migration code previews for top switches
```

## What Gets Audited

### Code Dependencies (Auto-detected)
- **JS/TS:** package.json, lock files, framework configs (Next.js, Vite, Webpack, etc.)
- **Python:** pyproject.toml, requirements.txt, Pipfile
- **Infrastructure:** Dockerfile, CI/CD configs, deployment platform configs
- **100+ tool-to-alternative mappings** covering bundlers, testing, linting, CSS, ORMs, auth, state management, HTTP clients, and more

### Development Tools (Interview-based)
- **AI Coding Assistants** — GitHub Copilot, Claude Code, Cursor, Windsurf, Replit
- **AI UI Builders** — v0, Google Stitch, Lovable, Bolt
- **AI Research Tools** — ChatGPT Deep Research, Perplexity, Gemini
- **Design Tools** — Figma, Sketch, Framer, Adobe XD
- **Deployment** — Vercel, Railway, Heroku, AWS, Netlify, Fly.io
- **Databases** — Supabase, Firebase, MongoDB, PlanetScale, Turso
- **Monitoring** — Sentry, LogRocket, Datadog, PostHog
- **API Testing** — Postman, Bruno, Hoppscotch, Thunder Client
- **CI/CD** — GitHub Actions, Jenkins, CircleCI, Travis CI

## Example Output

```
## Stack Radar Report

### Security Alerts
| Package        | CVE             | Severity | Fixed In |
|---------------|-----------------|----------|----------|
| jsonwebtoken  | GHSA-xxxx       | HIGH     | 9.0.3    |

### Code Dependencies
| Tool              | Verdict    | Recommendation      | Effort   |
|-------------------|------------|---------------------|----------|
| Jest + Babel      | SWITCH     | Vitest              | Low      |
| ESLint + Prettier | SWITCH     | Biome               | Low      |
| Moment.js         | SWITCH     | dayjs               | Low      |
| Cypress           | EVALUATE   | Playwright          | Medium   |

### Development Tools
| Tool              | Verdict    | Recommendation      | Effort   |
|-------------------|------------|---------------------|----------|
| GitHub Copilot    | EVALUATE   | Claude Code / Cursor | Low     |
| Heroku            | SWITCH     | Railway              | Medium  |
| No monitoring     | SWITCH     | Sentry (free tier)   | Low     |
| Postman           | EVALUATE   | Bruno                | Low     |

### Migration Preview: Jest → Vitest
Step 1: Remove jest, babel-jest, @babel/core (5 packages)
Step 2: Add vitest, @vitest/coverage-v8
Step 3: [shows YOUR jest.config.ts converted to vitest.config.ts]
Step 4: [shows YOUR test file with syntax changes highlighted]
```

## Install

```bash
claude plugin add --from github:zineelena9-rgb/stack-radar
```

No API keys. No config files. No dependencies.

## Usage

Just ask Claude:

- `"scan my stack"` — full audit (code deps + dev tools)
- `"analyze my dependencies"` — code deps only
- `"find better tools"` — code deps + dev tools
- `"is there something better than webpack?"` — specific tool lookup
- `"audit my tech stack"` — full audit
- `"what tools should I use?"` — dev tools focused
- `"am I using the best tools?"` — dev tools focused

## What Makes This Different

| Feature | Stack Radar | Manual Research | Dependabot/Renovate |
|---------|------------|-----------------|---------------------|
| Scans code dependencies | Yes (auto) | You do it | Yes |
| Audits dev tools & workflow | Yes (interview) | You do it | No |
| Security CVE scanning | Yes (OSV.dev) | You check manually | Yes (alerts only) |
| Finds alternatives | Yes (150+ mappings) | You Google it | No |
| Live market data | Yes (npm, PyPI, GitHub) | You check each | No |
| Migration code previews | Yes (actual diffs) | You write it | No |
| Opinionated verdicts | SWITCH/EVALUATE/KEEP | "It depends" | "Update available" |
| Covers AI tools | Yes | You follow Twitter | No |
| Works in minutes | Yes | Hours | Different purpose |

**The key insight:** Dependabot tells you "webpack 5.91 is available." Stack Radar tells you "switch to Vite — here's why, with numbers, and here's the migration code."

## Safety-First Recommendations

Stack Radar **never recommends an unsafe package.** Every alternative goes through a safety gate before it appears in your report:

- **CVE scanned** — alternatives are checked against OSV.dev for known vulnerabilities
- **Deprecation checked** — deprecated packages are never recommended
- **License verified** — won't recommend GPL to replace your MIT dependency
- **Maintenance validated** — checks maintainer count, release recency, maintenance score
- **Safety badge on every recommendation** — ✅ SAFE, ⚠️ REVIEW, or blocked entirely

If all alternatives fail safety checks, Stack Radar recommends staying on your current tool with a version upgrade. It will never trade one risk for another.

## Plugin Security & Privacy

Stack Radar itself is **100% markdown** — zero executable code.

- **Read-only** — never writes, modifies, or deletes files
- **No source code exposure** — only searches public APIs with package names
- **No API keys required** — all data sources are free and unauthenticated
- **No telemetry** — zero tracking, zero analytics, zero phone-home
- **Fully auditable** — read every file in under 10 minutes

See [SECURITY.md](SECURITY.md) for the full security policy.

## Supported Ecosystems

| Ecosystem | Status |
|-----------|--------|
| JavaScript / TypeScript (npm) | Supported |
| Python (PyPI) | Supported |
| Development Tools & Workflow | Supported |
| Go | Planned |
| Rust | Planned |
| Java / Kotlin | Planned |

## How It's Built

```
stack-radar/
├── .claude-plugin/plugin.json
├── skills/stack-radar/
│   ├── SKILL.md                           # The brain (combined workflow)
│   └── references/
│       ├── alternatives-db.md             # 100+ code dependency mappings
│       ├── dev-tools-db.md                # 40+ dev tool mappings
│       ├── evaluation-criteria.md         # Scoring rubric
│       ├── api-reference.md               # Data source endpoints
│       ├── security-scanning.md           # CVE scanning guide
│       └── migration-codegen.md           # Migration code templates
├── README.md
├── SECURITY.md
└── LICENSE (MIT)
```

No scripts. No binaries. No dependencies. Just structured knowledge that makes Claude smarter about your entire toolchain.

## Contributing

Found a tool mapping that's wrong or missing? PRs welcome!

- **Code dependency alternatives** → edit `references/alternatives-db.md`
- **Dev tool alternatives** → edit `references/dev-tools-db.md`
- **New ecosystem support** → open an issue first

## License

[MIT](LICENSE)

---

<p align="center">
  Built with Claude Code
</p>
