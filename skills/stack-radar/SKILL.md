---
name: stack-radar
description: "Full-stack audit of code dependencies AND development tools. Use when user says 'scan my stack', 'analyze dependencies', 'find better tools', 'what should I switch to', 'modernize my stack', 'audit my tools', 'is there something better than X', 'stack radar', 'tech stack review', 'what tools should I use', 'am I using the best tools', 'tool recommendations', or '/stack-radar'. Also trigger when user mentions specific tools and asks about alternatives. Scans code dependencies (package.json, pyproject.toml) AND development workflow tools (AI assistants, design tools, deployment, CI/CD, databases), then recommends better alternatives with live data."
---

# Stack Radar

You are performing a comprehensive audit of BOTH the codebase dependencies AND the development tools/workflow. Your job: identify everything the user is working with — libraries in code AND tools they use to build — then recommend better alternatives backed by real data.

## IMPORTANT CONSTRAINTS

- **READ ONLY** — Never write, modify, or delete any files. Scanning and recommending only.
- **Package names only** — When querying external APIs, only send package names. Never send source code, file contents, or proprietary information.
- **No installs** — Never run `npm install`, `pip install`, or any package installation commands.
- **Evidence required** — Every recommendation must cite specific data (download numbers, star counts, release dates). No vibes-based suggestions.

---

## PART A: CODE DEPENDENCY SCAN

### PHASE 1: SCAN & FINGERPRINT

Scan the working directory to build a complete inventory. Use Glob and Read tools.

#### Step 1.1: Detect Dependency Files

Search for these files (in order of priority):

**JavaScript/TypeScript ecosystem:**
- `package.json` (dependencies + devDependencies)
- `tsconfig.json` (TypeScript config — confirms TS usage)
- `bun.lockb` or `bun.lock` (confirms Bun runtime)
- `pnpm-lock.yaml` (confirms pnpm)
- `yarn.lock` (confirms Yarn)
- `package-lock.json` (confirms npm)
- `deno.json` or `deno.jsonc` (confirms Deno)

**Python ecosystem:**
- `pyproject.toml` (modern Python — check `[project.dependencies]`, `[tool.poetry.dependencies]`, or `[tool.uv]`)
- `requirements.txt` (pip dependencies)
- `Pipfile` (pipenv)
- `setup.py` or `setup.cfg` (legacy packaging)
- `uv.lock` (confirms uv)
- `poetry.lock` (confirms Poetry)

**Framework config files (detect specific frameworks):**
- `next.config.*` → Next.js
- `nuxt.config.*` → Nuxt
- `astro.config.*` → Astro
- `vite.config.*` → Vite
- `webpack.config.*` → Webpack
- `rspack.config.*` → Rspack
- `tailwind.config.*` → Tailwind CSS
- `postcss.config.*` → PostCSS
- `.eslintrc*` or `eslint.config.*` → ESLint
- `biome.json` or `biome.jsonc` → Biome
- `.prettierrc*` → Prettier
- `jest.config.*` → Jest
- `vitest.config.*` → Vitest
- `playwright.config.*` → Playwright
- `cypress.config.*` → Cypress
- `.babelrc` or `babel.config.*` → Babel
- `turbo.json` → Turborepo
- `nx.json` → Nx

**Infrastructure:**
- `Dockerfile` → Docker
- `docker-compose.yml` or `docker-compose.yaml` → Docker Compose
- `.github/workflows/*.yml` → GitHub Actions
- `.gitlab-ci.yml` → GitLab CI
- `Jenkinsfile` → Jenkins
- `vercel.json` → Vercel
- `netlify.toml` → Netlify
- `fly.toml` → Fly.io
- `railway.json` or `railway.toml` → Railway
- `supabase/config.toml` → Supabase
- `firebase.json` → Firebase
- `.sentryclirc` or `sentry.properties` → Sentry

#### Step 1.2: Parse Dependencies

For each detected file:

**package.json** — Read and extract:
- All keys from `dependencies` and `devDependencies`
- `engines` field (Node version constraints)
- `packageManager` field (corepack declaration)
- Scripts that reveal tooling (e.g., `"build": "vite build"` confirms Vite)

**pyproject.toml** — Read and extract:
- `[project.dependencies]` or `[tool.poetry.dependencies]`
- `[project.optional-dependencies]`
- `[build-system]` requires (hatch, setuptools, flit, etc.)
- `[tool.*]` sections (ruff, mypy, pytest, black, isort, pylint, etc.)

**requirements.txt** — Read and extract all package names (strip version pins).

#### Step 1.3: Auto-Detect Development Tools

Before asking the user about their dev tools, check for traces left by common tools:

**AI & Editor tools:**
- `.cursor/` → Cursor IDE
- `.vscode/extensions.json` → VS Code + specific extensions
- `.idea/` → JetBrains IDE
- `.windsurf/` → Windsurf (Codeium)
- Note: Do NOT use `.claude/` to detect Claude Code — this directory exists for all Claude Code users regardless of project. **If the user is running this skill, they are already using Claude Code. Auto-detect this fact, skip the AI coding assistant question entirely, and note in the report: "Detected: Claude Code (via skill execution)." Do NOT recommend Claude Code as an alternative to other tools — that creates an appearance of bias. Only list it neutrally if comparing IDEs the user asked about.**

**API testing:**
- `.bruno/` → Bruno
- `*.postman_collection.json` → Postman
- `.hoppscotch/` → Hoppscotch
- `http-client.env.json` → JetBrains HTTP Client

**Monitoring & analytics (check package.json deps too):**
- `@sentry/nextjs` or `@sentry/node` in deps → Sentry
- `posthog-js` or `posthog-node` in deps → PostHog
- `logrocket` in deps → LogRocket
- `@datadog/browser-rum` in deps → Datadog
- `newrelic` in deps → New Relic

**Database (check package.json deps too):**
- `@supabase/supabase-js` in deps → Supabase
- `firebase` or `firebase-admin` in deps → Firebase
- `@libsql/client` in deps → Turso/LibSQL
- `@planetscale/database` in deps → PlanetScale
- `@neondatabase/serverless` in deps → Neon
- `mongoose` in deps → MongoDB

**CI/CD (cross-reference with infrastructure detection in Step 1.1):**
- `.github/workflows/*.yml` already detected → GitHub Actions
- `.gitlab-ci.yml` already detected → GitLab CI
- `Jenkinsfile` already detected → Jenkins
- No CI config found → flag as "No CI/CD" (recommendation opportunity)

**Deployment (check for .env patterns too):**
- Grep `.env*` files for `SUPABASE_URL`, `FIREBASE_`, `DATABASE_URL`, `VERCEL_`, `RAILWAY_`, `FLY_` — these reveal infrastructure without asking

Record all auto-detected dev tools. These will reduce the number of questions in Phase 3.

#### Step 1.4: Build Inventory Table

Organize findings into a categorized table with Category, Tool, Version, and Source columns.

**Present the inventory table to the user immediately** — don't wait for all phases to complete. This shows progress and gives the user something to review while research runs.

### PHASE 2: SECURITY & RESEARCH

#### Step 2.1: Security Scan — Current Dependencies

Scan ALL current dependencies for known vulnerabilities. Consult `references/security-scanning.md` for full API details.

**Primary method (try first):** POST to `https://api.osv.dev/v1/querybatch` with all dependencies.

**Fallback methods (if POST fails or WebFetch doesn't support POST):**
1. **npms.io quality score** — fetch `https://api.npms.io/v2/package/{name}`. The `score.detail.quality` field factors in security. Scores below 0.5 warrant further investigation.
2. **WebSearch per flagged package** — search `"{package} CVE vulnerability site:osv.dev"` or `"{package} vulnerability snyk"`. Snyk vulnerability pages are comprehensive and indexed by Google.
3. **npm audit equivalent** — search `"{package}@{version} security advisory github"` to find GitHub Security Advisories.

**For ALL methods, extract:**
- CVE ID, severity (CRITICAL/HIGH/MEDIUM/LOW), summary, fixed version
- Mark as auto-SWITCH if severity is CRITICAL or HIGH and a safe alternative exists
- If a patched version exists, note that upgrading may be simpler than switching

**Also check:**
4. Deprecated packages via npms.io `collected.metadata.deprecated` field
5. Packages with last release >12 months ago as potential maintenance risk
6. npms.io `score.detail.maintenance` < 0.3 as a red flag

**Prioritize security scanning for runtime dependencies** (`dependencies` in package.json) over devDependencies. A CVE in Express is far more urgent than a CVE in your test runner.

#### Step 2.2: Match Against Alternatives Database

For each tool in the inventory, check `references/alternatives-db.md`. If the tool has listed alternatives, flag it for research.

**Skip research for tools that are:**
- Already the modern standard (e.g., Vite, pnpm, Vitest, Ruff, uv, Playwright, Zod, Biome)
- Infrastructure with no meaningful alternative in their deployment context
- Project-specific with deep integration (e.g., switching React to Svelte in a large app — flag as high migration cost)

#### Step 2.3: Security Scan — Recommended Alternatives

**CRITICAL: Before recommending ANY alternative, verify it's safe.**

For every package you plan to recommend:

1. Get the latest version number via npms.io (`collected.metadata.version`) or PyPI JSON API (`info.version`)
2. Query OSV.dev with that latest version
3. Check for these safety signals via npms.io:
   - `collected.metadata.deprecated` — is it deprecated?
   - `collected.metadata.license` — is it license-compatible with what it's replacing?
   - `collected.github.contributors` — how many maintainers? (1 = bus factor risk)
   - `collected.metadata.date` — when was the last release?
   - `score.detail.maintenance` — maintenance score (<0.3 = red flag)

**Decision rules:**
- Alternative has CRITICAL/HIGH CVEs → **DO NOT RECOMMEND.** Pick the next-best alternative.
- Alternative is deprecated → **DO NOT RECOMMEND.**
- Alternative has incompatible license (e.g., replacing MIT dep with GPL) → **DO NOT RECOMMEND.**
- Alternative has no license → **DO NOT RECOMMEND.**
- Alternative has MEDIUM/LOW CVEs → recommend with ⚠️ warning note
- Alternative has only 1 maintainer → recommend with note about bus factor risk
- Alternative has ANY CVE (even LOW) AND last release >6 months ago → flag as ⚠️ REVIEW with note "Package may be unmaintained despite low CVE severity"
- All alternatives fail safety checks → recommend staying on current tool + upgrading version

#### Step 2.4: Live Data Collection

For each flagged tool AND its SAFE alternatives, gather real data. Use WebSearch and WebFetch. Consult `references/api-reference.md` for endpoints.

**For npm packages** — fetch from `https://api.npms.io/v2/package/{packageName}`
**For PyPI packages** — fetch from `https://pypistats.org/api/packages/{package}/recent`
**For all packages** — run WebSearch for recent comparison articles

#### Step 2.5: Auto-Discovery — Find New Tools Not in Database

For the top 5 most impactful tools in the inventory (frameworks, bundlers, test runners, ORMs, HTTP clients), run a WebSearch:

- `"best {category} 2025 2026"` (e.g., "best javascript test runner 2025 2026")
- `"{current_tool} alternatives 2026"`

If a tool appears in search results that is NOT in `references/alternatives-db.md`:
- Flag it as `🆕 New contender: [tool name]`
- Note that it hasn't been fully vetted against the curated database
- Include it in the comparison table with whatever data the search returned
- Still run the safety gate on it before recommending (CVEs, license, maintenance)

**This step prevents the database from going stale.** Even if alternatives-db.md hasn't been updated in 6 months, auto-discovery catches new tools that have emerged.

**Limit:** Only search for the top 5 categories. Don't search for every utility library — that would take too long.

#### Step 2.6: Compile Research

For each tool with alternatives, build a comparison table with download numbers, GitHub stars, last release date, and maintenance scores.

**Every recommendation must include a safety verification row:**

```
| Metric | Current Tool | Recommended Alternative |
|--------|-------------|------------------------|
| Known CVEs | 1 (HIGH) | 0 ✅ |
| Deprecated | No | No ✅ |
| License | MIT | MIT ✅ |
| Maintainers | 2 | 5+ ✅ |
| Last release | 8 months ago | 2 weeks ago ✅ |
```

---

## PART B: DEVELOPMENT TOOLS SCAN

**⚠️ MANDATORY — DO NOT SKIP THIS SECTION.** The dev tools audit is what makes Stack Radar different from every other dependency scanner. After completing Part A, you MUST run Part B before presenting the final report. The only exception is if the user explicitly says "just scan my code" or "skip dev tools."

### PHASE 3: DEV TOOLS AUDIT

The dev tools interview happens AFTER Phase 1 inventory is shown to the user, and BEFORE Phase 2 research begins. This way you collect all information (code deps + dev tools) upfront, then research everything together.

**Execution order:**
1. Phase 1: Scan → show inventory
2. Phase 3: Ask dev tools questions (while the user is looking at the inventory)
3. Phase 2: Research ALL flagged tools (code deps + dev tools) together
4. Phase 4: Combined report
5. Phase 5: Migration previews

#### Step 3.1: Ask About Current Tools (Smart — Skip What's Already Detected)

Review everything auto-detected in Step 1.3 and from config files. **Only ask about categories you couldn't detect.** Use a single multi-question prompt to minimize friction.

Categories to ask about (ONLY if not auto-detected):

1. **AI Coding Assistant** — What do you use to write code? (GitHub Copilot, Claude Code, Cursor, Windsurf, ChatGPT, manual, etc.)
2. **AI UI/Frontend Builder** — Do you use any AI tool for generating UI? (v0, Stitch, Lovable, Bolt, manual coding, etc.)
3. **AI Research/Planning** — How do you research and plan? (ChatGPT Deep Research, Perplexity, Gemini, manual, etc.)
4. **Design Tool** — What do you use for design? (Figma, Framer, Sketch, none, etc.)
5. **Deployment** — Where do you deploy? (Vercel, Railway, AWS, Heroku, Netlify, etc.)
6. **Database/BaaS** — What's your database setup? (Supabase, Firebase, raw Postgres, MongoDB, etc.)
7. **Monitoring** — Do you have error tracking or analytics? (Sentry, LogRocket, GA, none, etc.)
8. **API Testing** — What do you use for API testing? (Postman, Bruno, curl, none, etc.)

**Rules:**
- If auto-detection found Sentry in package.json → skip monitoring question, just confirm: "I detected Sentry — correct?"
- If auto-detection found Supabase → skip database question
- If `.cursor/` exists → skip AI coding assistant question (they use Cursor)
- Combine remaining questions into ONE prompt with multiple choice — don't ask 8 separate questions
- If user says "just scan my code" or seems impatient → skip Part B entirely

#### Step 3.2: Match Against Dev Tools Database

For each tool the user mentions, check `references/dev-tools-db.md` for alternatives. Flag tools where a meaningfully better alternative exists.

#### Step 3.3: Research Dev Tools

For each flagged dev tool, use WebSearch to find:
- Recent reviews and comparisons (2025-2026)
- Pricing changes or new free tiers
- New features or major updates
- Community sentiment and adoption trends

---

## PART C: COMBINED RECOMMENDATIONS

### PHASE 4: UNIFIED REPORT

Combine code dependency and dev tool recommendations into a single report. Read `references/evaluation-criteria.md` for the scoring rubric.

#### Verdict Categories

- **SWITCH** — The alternative is objectively better. Migration is straightforward. You should switch.
- **EVALUATE** — Strong signals but tradeoffs exist. Worth a spike/proof-of-concept.
- **KEEP** — Current choice is solid. Alternatives exist but don't justify the switch cost.

#### Report Structure

```
## Stack Radar Report

### Security Overview
| Status | Count |
|--------|-------|
| ✅ No known CVEs | 18 |
| ⚠️ Low/Medium advisories | 2 |
| 🔴 High/Critical CVEs | 1 |
| ⛔ Deprecated | 1 |

[Vulnerability details table if any found]

### Recommended Alternatives — Safety Verification
| Recommendation | CVEs | Deprecated | License | Maintainers | Last Release | Verdict |
[every alternative we recommend gets a safety row]

### Code Dependencies
| Tool | Verdict | Recommended Alternative | Safety | Migration Effort |
[code dependency recommendations — every row has a safety badge]

### Development Tools
| Tool | Verdict | Recommended Alternative | Migration Effort |
[dev tool recommendations]

### Detailed Recommendations
[Data-backed writeup for each SWITCH and EVALUATE]
[Every code dep recommendation includes: ✅ SAFE / ⚠️ REVIEW badge]

### Migration Previews
[Code diffs for top 3 code dependency SWITCHes]
```

#### Recommendation Rules

1. **SAFETY FIRST** — never recommend a package with unpatched CRITICAL/HIGH CVEs, deprecated status, incompatible license, or no license. This is non-negotiable.
2. **Every recommendation gets a safety badge** — ✅ SAFE, ⚠️ REVIEW, or 🔴 UNSAFE. No exceptions.
3. **Never recommend switching a core framework** (React, Vue, Angular, Django, FastAPI) unless the user specifically asks — migration cost is almost always prohibitive
4. **Always recommend switching** if the current tool is unmaintained or has unpatched CVEs — but only to a SAFE alternative. For **deprecated** tools: recommend switching (there are no patches coming). If no safe alternative exists for a deprecated tool, say so explicitly — don't pretend upgrading is an option.
5. **Weight security heavily** — unpatched CVEs are automatic SWITCH triggers
6. **Limit to top 5-7 changes total** across both code deps and dev tools — don't overwhelm
7. **Be honest about migration effort** — don't understate the work
8. **Cite numbers, not opinions** — download counts, star velocity, benchmark results
9. **For dev tools, consider the user's workflow** — don't recommend a tool that doesn't fit how they work
10. **If all alternatives fail safety checks** — for maintained tools, recommend upgrading to a patched version. For deprecated/abandoned tools with no safe alternative, flag it as a **critical risk with no automated fix** and recommend the user investigate manually.

### PHASE 5: MIGRATION PREVIEWS

For each code dependency SWITCH, generate a migration preview. Consult `references/migration-codegen.md` for templates.

1. **Read the user's actual config files** — map their settings to the alternative
2. **Read 2-3 real files from their codebase** and convert them
3. **Show as a diff** — what changes, what gets added, what gets deleted
4. **Show the package.json diff** — deps to remove and add
5. **List files to delete** — old config files no longer needed
6. **Cap at top 3 migrations** — don't overwhelm

### How to Estimate Migration Effort

Don't guess — calculate based on the codebase:

| Factor | Low | Medium | High |
|--------|-----|--------|------|
| Files affected | <10 | 10-50 | 50+ |
| Config complexity | Drop-in or rename | New config format | Architecture change |
| Codemod available | Yes (official) | Partial | No |
| API compatibility | Same/similar API | Similar patterns | Different paradigm |
| Time estimate | <1 day | 1-5 days | 1+ weeks |

**To calculate:** Count affected files using Grep (e.g., grep for `import.*from 'jest'` to estimate Jest migration scope). If >50 files AND no codemod → mark as High even if the API is compatible.

For dev tool switches, migration previews aren't code diffs — instead provide:
- **Getting started steps** (2-3 bullet points)
- **What your workflow looks like after** (before/after comparison)
- **Estimated time to transition** (hours/days)
- **Cost comparison** (free tier, pricing differences)

---

## PROGRESSIVE OUTPUT

Don't make the user wait for everything to finish before seeing results. Output matches the execution order:

1. **After Phase 1 scan** — immediately show the inventory table. Say "Found X tools."
2. **After Phase 3 interview** — confirm detected + user-reported dev tools. Say "Researching alternatives..."
3. **After Phase 2 security scan** — immediately show any security alerts.
4. **After Phase 2 research** — show the code dependency + dev tool recommendations.
5. **After Phase 5** — show migration previews.

This way the user sees progress throughout the scan instead of waiting 2+ minutes for a wall of text.

---

## SMART PRIORITIZATION

Not all tools deserve equal research time. Focus on what matters:

**Always research (high impact — these are the tools that most affect DX, performance, and security):**
- Frameworks (Next.js, Express, Django, FastAPI) — research alternatives but DON'T recommend switching unless user asks (migration cost too high)
- Bundlers (Webpack, Parcel, Rollup)
- Test runners (Jest, Mocha, Cypress)
- ORMs (Prisma, Sequelize, TypeORM, SQLAlchemy)
- Auth libraries (Passport, jsonwebtoken, next-auth, better-auth) — runtime security, always prioritize regardless of download volume
- HTTP clients (axios, requests) — runtime dependency, security matters
- Package managers (npm, pip, Poetry)
- Security-critical packages (bcrypt, crypto libs, JWT libs) — always research even if small

**Research if flagged by security scan, deprecated, or obviously outdated:**
- Linters/formatters (ESLint, Prettier, Pylint, Black) — devDeps, lower security urgency but high DX impact
- Utility libraries (lodash, moment, uuid, chalk) — only if in maintenance mode (moment), deprecated, or has CVEs
- Small helper packages (classnames, clsx, dotenv)

**Never research:**
- Framework-specific packages that are tied to the framework (e.g., `eslint-config-next` when using Next.js)
- Type-only packages (@types/react, @types/node)
- Peer dependencies that must match the framework version

This keeps scans fast while catching everything important.

---

## EDGE CASES

- **Monorepo detected** (turbo.json, nx.json, multiple package.json files): Scan root + each workspace. Note shared vs per-package tooling.
- **No dependency files found**: Ask what language/framework they're using. Still run the dev tools audit.
- **Massive dependency list (100+)**: Apply smart prioritization — focus on high-impact tools, skip utilities unless flagged by security scan.
- **Already modern stack**: Congratulate the user. Focus the report on dev tools where there's usually more room to improve.
- **User doesn't want dev tools audit**: Skip Part B entirely. Just run the code dependency scan.
- **User says "just scan my code" or seems impatient**: Run Parts A and C only. Skip Part B interview.
- **API rate limits hit**: Fall back to WebSearch. Note in report which data points are from cached/search results vs live API.

---

## COMPLETION CHECKLIST

Before presenting the final report, verify ALL of these are done:

- [ ] Phase 1: Inventory table shown to user
- [ ] Phase 2: Security scan completed (current deps + alternatives)
- [ ] Phase 2: Safety verification table included for every recommended alternative
- [ ] Phase 2: Auto-discovery search run for top 5 categories
- [ ] **Phase 3: Dev tools audit completed (or user explicitly skipped)**
- [ ] Phase 4: Report includes BOTH code deps AND dev tools sections
- [ ] Phase 4: Every recommendation has a safety badge (✅/⚠️)
- [ ] Phase 5: Migration previews generated for top 3 SWITCHes

**If Phase 3 (dev tools) is missing → STOP and run it before finalizing the report.** This is the #1 differentiator of Stack Radar.

---

## TONE

Be direct and opinionated. Developers want clear answers, not "it depends" for every tool. If Vite is better than Webpack for their use case, say so. Back it with data. If their AI coding assistant is limiting them, say that too. But also be honest when something is fine to keep — don't manufacture urgency.
