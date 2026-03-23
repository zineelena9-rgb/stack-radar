# Development Tools & Workflow Database

Curated mapping of development tools, AI coding assistants, design tools, and workflow platforms to their modern alternatives. Consult this during the Dev Tools Scan phase.

> **Last updated:** March 2026

---

## IDEs & Editors

| Current | Alternatives | Rationale |
|---------|-------------|-----------|
| **VS Code** | Cursor, Windsurf, Zed | Cursor: VS Code fork with deep AI integration (multi-model, codebase-aware). Windsurf: AI-first IDE from Codeium with flow-based editing. Zed: Rust-based, fastest editor, built-in collaboration. VS Code is still the standard — EVALUATE others if you want deeper AI integration. |
| **JetBrains (IntelliJ/WebStorm/PyCharm)** | VS Code, Cursor, Zed | JetBrains has the best refactoring and language-specific tooling. Switch only if AI-assisted coding is a higher priority than IDE features. |
| **Sublime Text** | VS Code, Cursor, Zed | Sublime is fast but lacks the extension ecosystem and AI integration of modern editors. |
| **Vim/Neovim** | Neovim + AI plugins, Cursor, Zed | Neovim with Copilot/Avante plugins keeps the modal editing workflow with AI. Cursor/Zed for a full GUI experience. |

> **Note:** If the user is running this skill inside Claude Code, they're already using Claude Code as their AI coding assistant. No need to ask.

## AI Coding Assistants

| Current | Alternatives | Rationale |
|---------|-------------|-----------|
| **GitHub Copilot** | Claude Code, Cursor, Windsurf (Codeium), Augment, Cline | Claude Code: agentic (runs commands, edits files, creates PRs). Cursor: IDE-native, multi-model. Windsurf: free tier, flow-based. Augment: enterprise context. Evaluate based on workflow style. |
| **ChatGPT (for coding)** | Claude Code, Cursor, Gemini Code Assist | ChatGPT lacks file access and tool use in coding context. Claude Code and Cursor operate directly in your codebase. |
| **Replit AI** | Claude Code, Cursor, Bolt, Lovable | Replit locks you into their platform. Claude Code/Cursor work in any local environment. Bolt/Lovable for rapid prototyping. |
| **Amazon CodeWhisperer (Q Developer)** | GitHub Copilot, Claude Code, Cursor | Q Developer is AWS-focused. Broader tools offer more language/framework coverage. |

## AI UI/Frontend Builders

| Current | Alternatives | Rationale |
|---------|-------------|-----------|
| **v0 (Vercel)** | Google Stitch, Lovable, Bolt, Claude Code with frontend skill | v0 generates shadcn/ui components. Stitch: Google's full-page builder. Lovable: full app generation. Bolt: Stackblitz-based, runs in browser. |
| **Manual UI coding** | v0, Google Stitch, Lovable, Claude Code + 21st.dev | AI UI builders generate production-ready components in seconds. 21st.dev MCP provides component library search directly in Claude Code. |
| **Figma → manual code** | Figma to Code (AI), Locofy, Builder.io | These tools bridge design-to-code gap. Reduces handoff friction. |
| **Lovable** | Bolt, v0, Google Stitch | All are viable. Lovable for full apps, v0 for components, Stitch for Google ecosystem, Bolt for quick prototypes. |

## AI Research & Planning

| Current | Alternatives | Rationale |
|---------|-------------|-----------|
| **Manual research** | ChatGPT Deep Research, Perplexity Pro, Gemini Deep Research, Claude with deep-research skill | AI research tools synthesize multiple sources, find data you'd miss, and produce structured reports in minutes vs hours. |
| **ChatGPT Deep Research** | Perplexity Pro, Gemini Deep Research | Perplexity cites sources inline. Gemini integrates with Google data. ChatGPT Deep Research is thorough but slower. All are viable — use the one that fits your workflow. |
| **Perplexity** | ChatGPT Deep Research, Gemini Deep Research | Perplexity is great for quick factual lookups. ChatGPT/Gemini better for deep multi-source synthesis. |

## Design Tools

| Current | Alternatives | Rationale |
|---------|-------------|-----------|
| **Sketch** | Figma | Sketch is Mac-only, declining adoption. Figma is cross-platform and has won the market. |
| **Adobe XD** | Figma | Adobe discontinued XD (April 2024). Migrate immediately. |
| **Canva (for UI)** | Figma, Framer | Canva isn't built for UI/UX design. Use proper tools. |
| **No design tool** | Figma (free tier) | Every product benefits from visual design. Figma's free tier covers solo devs. |

> **Note:** Figma is the industry standard. If the user is already on Figma, mark as KEEP — no meaningful alternative exists.

## Project Management & Documentation

| Current | Alternatives | Rationale |
|---------|-------------|-----------|
| **Jira** | Linear, Plane, Notion, GitHub Issues/Projects | Jira is over-engineered for small teams. Linear is faster and cleaner. GitHub Projects for code-first teams. Notion for docs + light PM. |
| **Trello** | Linear, Notion, GitHub Projects | Trello is fine for simple boards but lacks depth. Linear/Notion scale better. |
| **Asana** | Linear, Notion | Similar to Jira — often too heavy for small/mid teams. |
| **Confluence** | Notion, GitBook, Mintlify | Confluence is tied to Atlassian ecosystem. Notion is more flexible. Mintlify/GitBook for developer docs specifically. |

## Deployment & Hosting

| Current | Alternatives | Rationale |
|---------|-------------|-----------|
| **Heroku** | Railway, Render, Fly.io, Vercel | Heroku removed free tier and is declining. Railway: modern Heroku replacement. Render: similar with free tier. Fly.io: edge deployment. Vercel: best for Next.js. |
| **AWS (raw)** | Vercel, Railway, Fly.io, SST | Raw AWS is complex. Higher-level platforms abstract the infra. SST bridges AWS power with DX. |
| **Netlify** | Vercel, Cloudflare Pages | Vercel has better Next.js support (they make Next.js). Cloudflare Pages for edge-first + Workers. Netlify is still fine for static sites. |
| **DigitalOcean App Platform** | Railway, Render | Railway/Render offer better DX and GitHub integration. DO App Platform is clunky. |

## CI/CD

| Current | Alternatives | Rationale |
|---------|-------------|-----------|
| **Jenkins** | GitHub Actions, GitLab CI | Jenkins requires self-hosting and maintenance. GitHub Actions is free for public repos and deeply integrated. |
| **CircleCI** | GitHub Actions | GitHub Actions covers most CircleCI use cases with simpler config and free minutes. |
| **Travis CI** | GitHub Actions | Travis CI declined after the free tier removal. GitHub Actions replaced it for most OSS projects. |
| **No CI/CD** | GitHub Actions | Every project should have at least lint + test + build in CI. GitHub Actions is free and takes 10 minutes to set up. |

## Databases & BaaS

| Current | Alternatives | Rationale |
|---------|-------------|-----------|
| **Firebase** | Supabase, Convex, PocketBase | Firebase is actively maintained by Google — not deprecated. Consider alternatives if you want: open-source (Supabase), SQL over NoSQL (Supabase/Postgres), self-hosted (PocketBase), or TypeScript-native real-time (Convex). Firebase is fine to KEEP if Google ecosystem works for you. |
| **MongoDB Atlas** | Supabase (Postgres), PlanetScale, Turso | Relational databases (Postgres) are resurging. Turso: edge-distributed SQLite. PlanetScale: serverless MySQL. |
| **Raw SQL hosting** | Supabase, Neon, Turso, PlanetScale | Managed database platforms offer connection pooling, branching, and edge distribution without ops overhead. |
| **Supabase** | Convex, Firebase | Supabase is already modern. Convex offers a different paradigm (reactive queries). Firebase for Google ecosystem lock-in. |

## Monitoring & Analytics

| Current | Alternatives | Rationale |
|---------|-------------|-----------|
| **No monitoring** | Sentry, LogRocket, Axiom | Every production app needs error tracking. Sentry is the standard for crash reporting. LogRocket for session replay. |
| **Google Analytics** | Plausible, Fathom, PostHog, Umami | GA is heavy, privacy-invasive. Plausible/Fathom: lightweight, privacy-first. PostHog: product analytics + session replay. Umami: self-hosted, open source. |
| **Datadog** | Grafana Cloud, Axiom | Datadog is expensive at scale. Grafana Cloud for open-source stack. Axiom for log management. |

## API Development

| Current | Alternatives | Rationale |
|---------|-------------|-----------|
| **Postman** | Bruno, Hoppscotch, Thunder Client | Bruno: git-friendly, offline-first, no cloud account needed. Hoppscotch: open-source, browser-based. Thunder Client: VS Code extension. |
| **Swagger/OpenAPI manual** | tRPC, Hono RPC, GraphQL | Type-safe API layers eliminate the need for separate API documentation. tRPC for TypeScript monorepos. |
