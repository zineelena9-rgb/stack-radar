# Evaluation Criteria

Use this rubric when comparing a current tool against its alternatives. Every recommendation must be grounded in observable data, not opinion.

---

## Safety Gate (MANDATORY — Checked Before Any Verdict)

Before assigning ANY verdict to an alternative, it MUST pass the safety gate:

| Check | Pass | Fail → Action |
|-------|------|----------------|
| No CRITICAL/HIGH CVEs | ✅ | 🔴 DO NOT RECOMMEND — pick next alternative |
| Not deprecated | ✅ | 🔴 DO NOT RECOMMEND — pick next alternative |
| Has a license | ✅ | 🔴 DO NOT RECOMMEND — unlicensed = all rights reserved |
| License compatible | ✅ | 🔴 DO NOT RECOMMEND — would force license change |
| Maintenance score >0.3 | ✅ | ⚠️ Can recommend with warning |
| >1 maintainer | ✅ | ⚠️ Can recommend with bus factor note |
| Released in last 12 months | ✅ | ⚠️ Can recommend with staleness note |

**Any 🔴 failure = do not recommend.** Move to the next alternative in alternatives-db.md. If ALL alternatives fail → recommend staying on current tool + version upgrade.

---

## Verdict Decision Matrix

### SWITCH (strong signal to migrate)

Assign SWITCH when the alternative **passes the safety gate** AND **3 or more** of these are true:
- Alternative has **2x+ weekly downloads** and growing
- Current tool's **last release is 6+ months old** while alternative released in last 3 months
- Alternative has **measurably better performance** (benchmarks, bundle size, startup time)
- Current tool has **known unpatched security vulnerabilities**
- Current tool is **officially deprecated** or in maintenance-only mode
- Migration effort is **Low** (drop-in replacement or <1 day of work)
- Alternative is **recommended by the ecosystem** (e.g., CRA → Vite by React team)

### EVALUATE (worth investigating)

Assign EVALUATE when:
- Alternative shows strong growth but migration has **medium effort**
- Alternative is better on paper but **ecosystem maturity** is lower
- Current tool works fine but alternative offers **significant DX improvement**
- Team would benefit from the switch but **timing isn't urgent**

### KEEP (current tool is fine)

Assign KEEP when:
- Current tool is **actively maintained** and has no critical issues
- Alternatives exist but offer **marginal improvements** that don't justify migration cost
- Migration effort is **High** relative to the benefit
- Current tool **is** the modern standard

---

## Data Points to Collect

### Downloads & Adoption (Weight: High)

| Signal | Where to Find | What It Means |
|--------|--------------|---------------|
| Weekly downloads | npms.io, pypistats.org | Raw adoption volume |
| Download trend (YoY) | Compare last-month to 6-months-ago | Growing = healthy, declining = risk |
| Dependent packages | npms.io `collected.npm.dependentsCount` | Ecosystem integration depth |

**How to interpret:**
- 10M+/week: Industry standard (React, Express, lodash)
- 1M-10M/week: Established tool (Vite, Prisma, Zustand)
- 100K-1M/week: Growing tool (Drizzle, Hono, Biome)
- <100K/week: Early stage or niche

### Maintenance Health (Weight: High)

| Signal | Where to Find | What It Means |
|--------|--------------|---------------|
| Last publish date | npms.io `collected.metadata.date` | Recency of updates |
| npms maintenance score | npms.io `score.detail.maintenance` | 0-1 composite score |
| Open issues count | npms.io `collected.github.issues.openCount` | Issue backlog size |
| Open issues ratio | openCount / starsCount | >0.05 = potential maintenance debt |

**Red flags:**
- No release in 12+ months → tool may be abandoned
- Maintenance score < 0.3 → poor maintenance signals
- Issue count growing with no PR activity → maintainer burnout

### Security (Weight: Critical)

| Signal | Where to Find | What It Means |
|--------|--------------|---------------|
| Known CVEs | WebSearch "{package} CVE" or "{package} vulnerability" | Active security issues |
| Deprecated status | npm/PyPI deprecation notices | Official end-of-life |

**Auto-SWITCH triggers:**
- Unpatched CVE older than 90 days
- Package marked as deprecated by maintainer
- Known supply chain compromise

### Performance (Weight: Medium-High)

| Signal | Where to Find | What It Means |
|--------|--------------|---------------|
| Bundle size | bundlephobia.com (npm), WebSearch | Client-side weight |
| Benchmark results | WebSearch "{tool} vs {alt} benchmark 2025 2026" | Measured performance |
| Cold start time | Relevant for serverless/edge deployment | Runtime overhead |

### Migration Cost Assessment (Weight: High)

| Factor | Low | Medium | High |
|--------|-----|--------|------|
| API compatibility | Drop-in replacement | Similar patterns, some rewrite | Completely different paradigm |
| Config changes | Rename config file | New config format | Architectural restructure |
| Codebase touch points | <10 files | 10-50 files | 50+ files or entire codebase |
| Time estimate | <1 day | 1-5 days | 1+ weeks |
| Risk | Easily reversible | Some risk, needs testing | Significant risk, needs staging |
| Ecosystem deps | All plugins/extensions available | Most available, some gaps | Missing critical integrations |

---

## Priority Ranking

When a scan reveals multiple possible switches, rank recommendations by:

1. **Security fixes first** — Deprecated/vulnerable tools get top billing
2. **Highest impact, lowest effort** — ESLint+Prettier→Biome, Jest→Vitest, pip→uv
3. **Performance wins** — Webpack→Vite, pandas→polars (when data is large)
4. **DX improvements** — Better error messages, faster feedback loops
5. **Bundle size** — Only relevant for client-side/edge-deployed code

Limit recommendations to **top 5-7 changes** unless user asks for exhaustive analysis. Developers get overwhelmed by 15 action items — focus on highest ROI.
