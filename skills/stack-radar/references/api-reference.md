# API Reference

Public, free, unauthenticated endpoints for gathering live data on packages. Use these during Phase 2 (Research) to get current numbers.

> **Security reminder:** Only send package names to these APIs. Never send source code, file contents, or proprietary information.

---

## npm Ecosystem

### npms.io — Best Single Source for npm

**Endpoint:** `https://api.npms.io/v2/package/{packageName}`

Scoped packages: `https://api.npms.io/v2/package/@scope%2Fname` (URL-encode the `/`)

**Key fields to extract:**

```
score.final                          → Overall score (0-1)
score.detail.quality                 → Code quality signals (0-1)
score.detail.popularity              → Adoption signals (0-1)
score.detail.maintenance             → Maintenance health (0-1)
collected.metadata.name              → Package name
collected.metadata.version           → Latest version
collected.metadata.date              → Last publish date (ISO 8601)
collected.metadata.description       → Package description
collected.metadata.license           → License type
collected.metadata.deprecated        → Deprecation notice (if any)
collected.npm.dependentsCount        → How many packages depend on this
collected.npm.starsCount             → npm stars
collected.github.starsCount          → GitHub stars
collected.github.forksCount          → GitHub forks
collected.github.subscribersCount    → GitHub watchers
collected.github.issues.openCount    → Open issues
collected.github.issues.count        → Total issues
collected.github.contributors[].commitsCount → Top contributor activity
collected.source.files.testsSize     → Test coverage signal
```

**Rate limit:** No auth required. Fair use (~10 req/sec should be fine).

**Why npms.io over npm registry directly:** npms.io pre-computes quality/maintenance/popularity scores. The raw npm registry only gives metadata.

### npm Downloads API

**Monthly downloads:**
`https://api.npmjs.org/downloads/point/last-month/{package}`

**Response:**
```json
{
  "downloads": 8423156,
  "start": "2026-02-20",
  "end": "2026-03-21",
  "package": "vite"
}
```

**Compare two time periods** (for trend analysis):
- Last month: `https://api.npmjs.org/downloads/point/last-month/{package}`
- 6 months ago: `https://api.npmjs.org/downloads/point/2025-09-01:2025-09-30/{package}`

**Bulk lookup (up to 128 packages):**
`https://api.npmjs.org/downloads/point/last-month/vite,webpack,esbuild,rspack`

**Rate limit:** No auth. Very generous limits.

---

## Python Ecosystem

### PyPI Stats API

**Recent downloads:**
`https://pypistats.org/api/packages/{package}/recent`

**Response:**
```json
{
  "data": {
    "last_day": 142856,
    "last_month": 4285690,
    "last_week": 1000000
  },
  "package": "fastapi",
  "type": "recent_downloads"
}
```

**Rate limit:** Per-IP, generous for reasonable use.

**Note:** PyPI package names are case-insensitive and normalize hyphens/underscores (e.g., `scikit-learn` = `scikit_learn`).

### PyPI JSON API (Package Metadata)

**Endpoint:** `https://pypi.org/pypi/{package}/json`

**Key fields:**
```
info.name                    → Package name
info.version                 → Latest version
info.summary                 → Description
info.license                 → License
info.home_page               → Homepage URL
info.project_urls.Source      → Source code URL
info.requires_python         → Python version requirement
info.classifiers             → Category tags
releases                     → All versions with upload dates
```

---

## GitHub API (Public, No Auth)

### Repository Info

**Endpoint:** `https://api.github.com/repos/{owner}/{repo}`

**Key fields:**
```
stargazers_count      → Stars
forks_count           → Forks
open_issues_count     → Open issues + PRs
pushed_at             → Last push date
created_at            → Repo creation date
license.spdx_id       → License identifier
archived              → Whether repo is archived
```

**Rate limit:** 60 requests/hour without auth. Enough for a single scan (typically 10-20 lookups).

### Latest Release

**Endpoint:** `https://api.github.com/repos/{owner}/{repo}/releases/latest`

**Key fields:**
```
tag_name              → Version tag
published_at          → Release date
```

---

## Bundlephobia (npm Bundle Size)

**Endpoint:** `https://bundlephobia.com/api/size?package={package}@{version}`

Or latest: `https://bundlephobia.com/api/size?package={package}`

**Key fields:**
```
size                  → Raw bundle size (bytes)
gzip                  → Gzipped size (bytes)
dependencyCount       → Number of dependencies
```

**Use for:** Client-side libraries where bundle size matters (HTTP clients, validation libs, utility libs). Less relevant for server-only packages.

---

## Usage Strategy

### For a typical scan (20 flagged tools):

1. **npms.io** for all npm packages (quality + popularity + maintenance in one call)
2. **npm downloads API** bulk endpoint for trend comparison
3. **pypistats.org** for all Python packages
4. **PyPI JSON API** for metadata on packages where pypistats lacks detail
5. **GitHub API** only when you need stars/maintenance for packages not covered by npms.io
6. **WebSearch** for recent comparison articles and benchmarks
7. **Bundlephobia** only for client-side bundle size comparisons

### Fallback strategy:

If an API call fails (rate limit, package not found):
- For npm: WebSearch `"{package} npm weekly downloads"` or check npmjs.com page
- For PyPI: WebSearch `"{package} pypi downloads"` or check pypistats.org web
- For GitHub: WebSearch `"{package} github stars"` — usually in first result snippet
- Never block the entire report on one failed API call — note the data gap and move on
