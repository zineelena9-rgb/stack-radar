# Security & CVE Scanning

## CRITICAL RULE: Scan Alternatives Too

**Never recommend a package without verifying it's safe first.** Stack Radar must CVE-scan BOTH:
1. The user's current dependencies
2. Every alternative we're about to recommend

If an alternative has known CVEs → do NOT recommend it. Pick the next-best alternative or recommend staying on the current tool with a version upgrade.

---

## OSV.dev API (Google — Free, No Auth)

The primary data source for vulnerability scanning. Covers npm, PyPI, Go, Rust, and more.

### Query by Package

**Endpoint:** `https://api.osv.dev/v1/query`
**Method:** POST
**Content-Type:** application/json

**Request body (npm):**
```json
{
  "package": {
    "name": "jsonwebtoken",
    "ecosystem": "npm"
  },
  "version": "9.0.2"
}
```

**Request body (PyPI):**
```json
{
  "package": {
    "name": "django",
    "ecosystem": "PyPI"
  },
  "version": "4.2.0"
}
```

**Response (when vulnerabilities exist):**
```json
{
  "vulns": [
    {
      "id": "GHSA-xxxx-yyyy-zzzz",
      "summary": "Brief description of the vulnerability",
      "severity": [
        {
          "type": "CVSS_V3",
          "score": "CVSS:3.1/AV:N/AC:L/PR:N/UI:N/S:U/C:H/I:N/A:N"
        }
      ],
      "affected": [
        {
          "ranges": [
            {
              "type": "SEMVER",
              "events": [
                { "introduced": "0" },
                { "fixed": "9.0.3" }
              ]
            }
          ]
        }
      ],
      "references": [
        { "type": "ADVISORY", "url": "https://github.com/advisories/GHSA-..." }
      ],
      "database_specific": {
        "severity": "HIGH"
      }
    }
  ]
}
```

**Response (no vulnerabilities):**
```json
{
  "vulns": []
}
```

### Batch Query (Multiple Packages)

**Endpoint:** `https://api.osv.dev/v1/querybatch`
**Method:** POST

**Request body:**
```json
{
  "queries": [
    {
      "package": { "name": "lodash", "ecosystem": "npm" },
      "version": "4.17.21"
    },
    {
      "package": { "name": "axios", "ecosystem": "npm" },
      "version": "1.6.7"
    }
  ]
}
```

**Response:**
```json
{
  "results": [
    { "vulns": [] },
    { "vulns": [...] }
  ]
}
```

### Rate Limits

- No authentication required
- No documented rate limit, but be reasonable (batch queries preferred)
- Covers: npm, PyPI, Go, crates.io, Maven, NuGet, Packagist, RubyGems, and more

### Fallback Strategy (When POST Requests Fail)

WebFetch may not support POST requests. When OSV.dev batch queries fail, use these fallbacks in order:

**Fallback 1: npms.io quality score (npm packages)**
- Fetch `https://api.npms.io/v2/package/{name}` (GET request — always works)
- Check `score.detail.quality` — this factors in security signals
- Scores below 0.5 warrant further investigation
- Also check `collected.metadata.deprecated` for deprecation status

**Fallback 2: WebSearch for specific CVEs**
- Search: `"{package}@{version}" CVE OR vulnerability site:osv.dev`
- Search: `"{package}" security advisory site:github.com`
- Search: `"{package}" vulnerability snyk`
- Snyk vulnerability pages are comprehensive and well-indexed

**Fallback 3: GitHub Advisory Database (via WebSearch)**
- Search: `"{package}" site:github.com/advisories`
- GitHub Security Advisories cover most npm and PyPI packages

**Fallback 4: npm audit equivalent**
- Search: `"{package}@{version}" security advisory`
- Check the package's GitHub repo issues for security labels

**Important:** When using fallback methods:
- Note in the report: "Security data from web search (OSV.dev API unavailable)"
- Be conservative — if you can't verify safety, flag as ⚠️ REVIEW rather than ✅ SAFE
- Never mark an alternative as ✅ SAFE unless you have positive confirmation of no CVEs

---

## Severity Classification

| CVSS Score | Severity | Action |
|-----------|----------|--------|
| 9.0 - 10.0 | CRITICAL | Immediate SWITCH if safe alternative exists, or upgrade to patched version |
| 7.0 - 8.9 | HIGH | Strong SWITCH signal, prioritize in recommendations |
| 4.0 - 6.9 | MEDIUM | Note in report, factor into SWITCH/EVALUATE decision |
| 0.1 - 3.9 | LOW | Mention but don't change verdict based on this alone |

**How to extract severity from OSV response:**

1. **Best option:** Check `database_specific.severity` — returns a simple string like "HIGH", "CRITICAL", "MEDIUM", "LOW". Use this when available.
2. **Fallback:** Parse the CVSS vector string from `severity[].score` (e.g., `CVSS:3.1/AV:N/AC:L/PR:N/UI:N/S:U/C:H/I:N/A:N`). The numeric score is NOT directly in this field — you need to either:
   - Look for a separate numeric `score` field in the severity object
   - Or WebSearch `"GHSA-xxxx" severity` to get the numeric CVSS score
   - Or use `database_specific.severity` which is simpler and almost always present
3. **If neither exists:** WebSearch the CVE ID to determine severity from Snyk or NVD pages.

**Prefer `database_specific.severity` — it's the simplest and most reliable field.**

---

## Three-Pass Security Scan

### Pass 1: Scan Current Dependencies

1. Build batch query with ALL dependencies + their pinned versions
2. POST to `/v1/querybatch`
3. For any package with vulns: extract severity, CVE ID, summary, fixed version
4. Separate into runtime deps vs devDependencies (runtime CVEs are more urgent)

### Pass 2: Scan Recommended Alternatives

Before finalizing ANY recommendation:

1. For every alternative you plan to recommend, query OSV.dev with the LATEST version of that package
2. To find the latest version: check npms.io (`collected.metadata.version`) or PyPI JSON API (`info.version`)
3. If alternative has CRITICAL or HIGH CVEs → **DO NOT RECOMMEND IT**
   - Pick the next-best alternative from alternatives-db.md
   - If all alternatives have CVEs → recommend staying on current tool + upgrading to patched version
4. If alternative has MEDIUM or LOW CVEs → still recommend but add a warning note

### Pass 3: Verify Safe Recommendations

Every recommendation in the final report must include a safety badge:

```
#### SWITCH: jsonwebtoken → jose
✅ **Security: CLEAR** — jose (latest) has zero known CVEs
```

or if there are minor issues:

```
#### EVALUATE: requests → httpx
⚠️ **Security: 1 LOW severity advisory** — GHSA-xxxx (information disclosure in proxy handling). Low risk, actively maintained.
```

**NEVER output a recommendation without a security badge.** This is non-negotiable.

---

## Supply Chain Risk Signals

Beyond CVEs, check these signals for BOTH current and recommended packages:

### Via npms.io API

```
collected.metadata.deprecated        → Package is deprecated (auto-SWITCH)
collected.github.contributors        → Maintainer count (1 = bus factor risk)
collected.metadata.date              → Last publish date (>12 months = risk)
collected.github.issues.openCount    → Issue backlog
score.detail.maintenance             → 0-1 composite score (<0.3 = red flag)
```

### Via npm registry / PyPI JSON API

**npm deprecation check:** If `collected.metadata.deprecated` is non-null, the package is officially deprecated by its maintainer. This is an auto-SWITCH signal.

**PyPI classifiers:** Check for `Development Status :: 7 - Inactive` or `Development Status :: 1 - Planning` which indicate abandoned or immature packages.

### Red Flags (apply to both current AND alternatives)

| Signal | Threshold | Risk Level |
|--------|-----------|------------|
| Last release >12 months ago | High | May be abandoned |
| Last release >24 months ago | Critical | Likely abandoned |
| Only 1 maintainer | Medium | Bus factor risk |
| Maintenance score <0.3 | High | Poor maintenance signals |
| Deprecated flag set | Critical | Maintainer says don't use |
| Open issues growing with no PR activity | Medium | Maintainer burnout |
| <1000 weekly downloads | Medium | Low adoption = less battle-tested |

**NEVER recommend a package that has red-flag signals worse than the current package.** The goal is to make things better, not trade one risk for another.

---

## License Compatibility

Before recommending an alternative, verify license compatibility:

### Via npms.io or PyPI JSON API

```
collected.metadata.license    → License type (npm)
info.license                  → License type (PyPI)
```

### Compatibility Matrix

| Current License | Compatible Alternatives | Incompatible |
|----------------|------------------------|--------------|
| MIT | MIT, BSD, ISC, Apache-2.0, Unlicense | GPL (any), AGPL |
| Apache-2.0 | MIT, BSD, ISC, Apache-2.0 | GPL-2.0 (one-way), AGPL |
| BSD | MIT, BSD, ISC, Apache-2.0 | GPL (any), AGPL |
| ISC | MIT, BSD, ISC, Apache-2.0 | GPL (any), AGPL |
| GPL-3.0 | GPL-3.0, AGPL-3.0 | MIT, BSD, Apache (can use GPL deps, but output must be GPL) |

**Rules:**
- If user's PROJECT is MIT/BSD/Apache and alternative dep is GPL → **do not recommend** (GPL dependency forces the entire project to be GPL-licensed, which the user may not want)
- If user's PROJECT is GPL and alternative dep is MIT/BSD → safe to recommend (permissive deps are fine in GPL projects)
- If replacing an MIT dep with another MIT dep → always safe
- If license is unknown or custom → flag with ⚠️ and note "verify license compatibility before adopting"
- **NEVER recommend a package with no license** — it's legally "all rights reserved"
- **When in doubt:** Check the user's project LICENSE file. If it's MIT/BSD/Apache (most projects), avoid recommending GPL dependencies.

---

## Deprecated Package Detection

### npm

Check `collected.metadata.deprecated` via npms.io. If non-null, the package is officially deprecated. Common examples:
- `request` — deprecated since 2020
- `tslint` — deprecated since 2019
- `create-react-app` — deprecated since 2023
- `node-sass` — deprecated in favor of dart sass

### PyPI

Check `info.classifiers` via `https://pypi.org/pypi/{package}/json` for:
- `Development Status :: 7 - Inactive`
- Also check `info.description` for deprecation notices

### WebSearch fallback

If API doesn't clearly indicate deprecation, search: `"{package name}" deprecated OR "end of life" OR "no longer maintained"`

**Deprecated packages are always auto-SWITCH** unless no safe alternative exists.

---

## Security Report Format

The security section of the Stack Radar report should look like this:

```
## Security Overview

### Your Dependencies
| Status | Count |
|--------|-------|
| ✅ No known CVEs | 18 |
| ⚠️ Low/Medium advisories | 2 |
| 🔴 High/Critical CVEs | 1 |
| ⛔ Deprecated | 1 |

### Vulnerability Details
| Package | Version | CVE | Severity | Fixed In | Action |
|---------|---------|-----|----------|----------|--------|
| jsonwebtoken | 9.0.2 | GHSA-xxxx | HIGH | 9.0.3 | Upgrade or switch to jose |
| moment | 2.30.1 | — | MAINTENANCE MODE | — | Consider dayjs |

### Recommended Alternatives — Security Verification
| Recommendation | CVEs | Deprecated | Maintainers | Last Release | License | Verdict |
|---------------|------|------------|-------------|-------------|---------|---------|
| jose (latest) | 0 | No | 3+ | <3 months | MIT | ✅ SAFE |
| dayjs (latest) | 0 | No | 5+ | <3 months | MIT | ✅ SAFE |
| vitest (latest) | 0 | No | 10+ | <1 month | MIT | ✅ SAFE |
| biome (latest) | 0 | No | 20+ | <1 month | MIT | ✅ SAFE |
```

This gives users full confidence that every recommendation has been security-verified.
