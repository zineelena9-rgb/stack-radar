# Changelog

## v2.2.0 (2026-03-22)

Four fixes to eliminate weaknesses:

### Auto-Discovery Search
- For top 5 tool categories, runs live WebSearch for `"best {category} 2025 2026"` to find NEW tools not yet in the curated database
- New tools flagged as `🆕 New contender` with note they haven't been fully vetted
- Prevents the alternatives database from going stale between updates

### Dev Tool Auto-Detection
- Scans for 20+ tool traces in the codebase (.cursor/, .bruno/, @sentry/nextjs in deps, SUPABASE_URL in .env, etc.)
- Auto-detects AI editors, API testing tools, monitoring, databases, and deployment platforms
- Skips interview questions for already-detected tools — less friction
- Combines remaining questions into a single prompt

### Smarter CVE Fallback
- When OSV.dev POST requests fail, falls back to: npms.io quality scores → WebSearch for CVEs on osv.dev/snyk/GitHub Advisories
- Conservative approach: if safety can't be positively confirmed, flags as ⚠️ REVIEW instead of ✅ SAFE
- Documents which data source was used in the report

### Progressive Output + Smart Prioritization
- Shows inventory table immediately after Phase 1 (user sees progress during scan)
- Shows security alerts as soon as they're found
- Prioritizes high-impact tools (frameworks, bundlers, ORMs) over utility libraries
- Skips research on type definitions, framework-tied packages, and small helpers
- Handles "just scan my code" for users who want to skip dev tools interview

## v2.1.0 (2026-03-22)

### Safety-First Recommendations
- **Three-pass security scan**: scans current deps, then scans every alternative BEFORE recommending it
- Alternatives with CRITICAL/HIGH CVEs are automatically blocked — never recommended
- Deprecated packages are never recommended
- License compatibility verification — won't suggest GPL to replace MIT
- Supply chain risk signals: maintainer count, last release date, maintenance score
- Every recommendation includes a safety badge (✅ SAFE / ⚠️ REVIEW)
- Safety gate in evaluation criteria — alternatives must pass before ANY verdict is assigned
- If all alternatives fail safety checks → recommends staying on current tool + version upgrade

## v2.0.0 (2026-03-22)

Major rewrite — Stack Radar now audits **both** code dependencies AND development tools.

### Development Tools Audit (NEW)
- Audits AI coding assistants, UI builders, research tools, design tools, deployment platforms, databases, monitoring, CI/CD, and API testing tools
- 60+ curated dev tool mappings across 10 categories
- Interview-based workflow discovery (skips categories already detected from config files)
- Researches latest pricing, features, and adoption trends via live web search
- Unified report combining code deps and dev tools in one view

### Code Dependency Scan (enhanced from v1.x)
- 100+ curated code dependency mappings (JS/TS + Python)
- Security CVE scanning via OSV.dev (batch queries, severity classification)
- Live data from npm, PyPI, GitHub, npms.io APIs
- Migration code generation with actual diffs from user's files
- SWITCH / EVALUATE / KEEP verdicts with migration effort estimates

### Infrastructure
- Zero executable code, read-only, no API keys, no telemetry
- 150+ total tool mappings (code deps + dev tools combined)
- Fully auditable — every file is human-readable markdown
