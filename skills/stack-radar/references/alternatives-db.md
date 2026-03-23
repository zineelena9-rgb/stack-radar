# Alternatives Database

Curated mapping of tools to their modern alternatives. Each entry includes the migration rationale. Only consult entries relevant to the scanned stack — do not load this entire file into recommendations.

> **Last updated:** March 2026 | **Scope:** JavaScript/TypeScript + Python

---

## JavaScript / TypeScript Ecosystem

### Bundlers & Build Tools

| Current | Alternatives | Rationale |
|---------|-------------|-----------|
| **webpack** | vite, rspack, esbuild | Vite dominates new projects. Rspack is webpack-compatible but 5-10x faster (Rust). esbuild for pure bundling speed. |
| **parcel** | vite | Parcel's DX was the draw — Vite matches it with larger ecosystem and faster HMR. |
| **rollup** | vite (uses rollup internally), tsup, unbuild | Rollup is still excellent for libraries. tsup/unbuild are simpler wrappers for lib authors. |
| **esbuild** | vite (for apps), tsup (for libs) | esbuild alone lacks HMR/dev server. Vite wraps esbuild with full DX. Keep esbuild if used as a direct bundler in a pipeline. |
| **gulp** | npm scripts, vite, turbopack | Gulp is legacy. Most tasks it handled are now built into modern bundlers or simple npm scripts. |
| **grunt** | npm scripts, vite | Grunt is effectively abandoned. Migrate immediately. |

### Transpilers & Compilers

| Current | Alternatives | Rationale |
|---------|-------------|-----------|
| **babel** | swc, esbuild, oxc | SWC is the direct replacement — Rust-based, 20-70x faster. esbuild also transpiles. Babel is only needed for exotic plugins without SWC equivalents. |
| **ts-node** | tsx, swc-node, bun | tsx (powered by esbuild) is the modern standard — zero-config, fast. bun runs TS natively. |
| **tsc (for emit)** | swc, tsup, esbuild | Keep tsc for type-checking only. Use SWC/esbuild/tsup for actual emit — 10-50x faster. |

### JavaScript Runtimes

| Current | Alternatives | Rationale |
|---------|-------------|-----------|
| **node.js** | bun, deno | Bun: faster startup, built-in bundler/test runner/package manager. Deno: secure by default, built-in TS. Both are maturing but Node has the deepest ecosystem. EVALUATE, not blind switch. |

### Package Managers

| Current | Alternatives | Rationale |
|---------|-------------|-----------|
| **npm** | pnpm, bun, yarn (berry) | pnpm: 2-3x faster installs, strict dependency resolution, disk-efficient. bun: fastest installs. yarn berry: PnP mode eliminates node_modules. |
| **yarn (v1/classic)** | pnpm, bun | Yarn Classic is maintenance-only. pnpm is the natural upgrade path. |

### Frameworks (Web)

| Current | Alternatives | Notes |
|---------|-------------|-------|
| **create-react-app** | vite + react, next.js, remix | CRA is officially deprecated. Immediate migration recommended. |
| **gatsby** | astro, next.js | Gatsby adoption is declining sharply. Astro excels at content-heavy sites (Gatsby's core use case) with better performance. |
| **express** | hono, fastify, elysia, h3 | Hono: ultrafast, works everywhere (edge, Bun, Node, Deno, CF Workers). Fastify: mature, plugin ecosystem, 2-3x faster than Express. Elysia: Bun-native, type-safe. |
| **koa** | hono, fastify | Koa middleware model was innovative but Hono/Fastify offer more with better performance. |
| **nuxt 2** | nuxt 3 | Nuxt 2 is legacy. Nuxt 3 is a ground-up rewrite with Nitro server engine and Vue 3. |

### Testing

| Current | Alternatives | Rationale |
|---------|-------------|-----------|
| **jest** | vitest | Vitest is Jest-compatible API with native ESM, Vite's transform pipeline, 3-8x faster on most projects. Migration is usually <1 hour for typical projects. |
| **mocha** | vitest, jest | Mocha requires separate assertion/mock libraries. Vitest is batteries-included and faster. |
| **jasmine** | vitest | Jasmine is legacy. Vitest offers identical BDD syntax with modern tooling. |
| **karma** | vitest (with happy-dom/jsdom), playwright | Karma is deprecated. Use Vitest for unit tests, Playwright for browser tests. |
| **cypress** | playwright | Playwright: faster, multi-browser, better CI support, auto-wait, codegen. Cypress still has better component testing DX. |
| **enzyme** | react-testing-library | Enzyme is abandoned (no React 18+ support). React Testing Library is the standard. |
| **sinon** | vitest built-in mocks, jest mocks | Modern test runners include mocking. Sinon is unnecessary overhead in most setups. |

### Linting & Formatting

| Current | Alternatives | Rationale |
|---------|-------------|-----------|
| **eslint + prettier** | biome | Biome: single tool for lint + format, 25-100x faster (Rust), near-complete ESLint rule coverage. Dramatically simplifies config. |
| **eslint (alone)** | biome, oxlint | oxlint is fastest (50-100x), handles lint only. Biome does lint + format. Both Rust-based. |
| **prettier (alone)** | biome, dprint | Biome replaces both ESLint and Prettier. dprint is Rust-based formatter with Prettier compatibility. |
| **tslint** | eslint with typescript-eslint, biome | TSLint has been deprecated since 2019. Immediate migration required. |
| **standard** | biome | Standard was opinionated ESLint — Biome is opinionated AND fast. |

### CSS & Styling

| Current | Alternatives | Rationale |
|---------|-------------|-----------|
| **styled-components** | tailwind css, panda css, vanilla-extract | Styled-components has runtime CSS cost. Tailwind (zero-runtime, utility-first) dominates. Panda CSS for styled-system fans wanting zero-runtime. |
| **emotion** | tailwind css, panda css | Same runtime cost issue as styled-components. |
| **sass/scss** | tailwind css, postcss with nesting | Sass is still fine for component libs, but Tailwind has largely replaced it in app development. Native CSS nesting reduces the need for Sass. |
| **less** | tailwind css, sass, postcss | Less is declining. Migrate to Tailwind or at minimum Sass. |
| **css modules** | tailwind css | CSS Modules are solid for scoping but Tailwind offers faster development with design consistency. |

### State Management

| Current | Alternatives | Rationale |
|---------|-------------|-----------|
| **redux** | zustand, jotai, react context | Zustand: 90% less boilerplate, similar patterns. Jotai: atomic model, great for complex state graphs. Redux Toolkit improved Redux significantly — if on RTK, migration is less urgent. |
| **redux (without RTK)** | zustand, redux toolkit | At minimum migrate to Redux Toolkit. Zustand if willing to change paradigms. |
| **mobx** | zustand, valtio | Zustand is simpler. Valtio has a similar proxy-based mental model to MobX but lighter. |
| **recoil** | jotai, zustand | Recoil is effectively unmaintained (Meta deprioritized). Jotai is the spiritual successor with active development. |
| **context api (heavy use)** | zustand, jotai | React Context causes unnecessary re-renders at scale. Zustand/Jotai solve this without provider wrapping. |

### HTTP Clients

| Current | Alternatives | Rationale |
|---------|-------------|-----------|
| **axios** | ky, ofetch, native fetch | Native fetch is now in Node 18+. ky wraps fetch with retries/hooks in 3KB. ofetch (from unjs) works isomorphically. Axios is 13KB+ with features most don't use. |
| **node-fetch** | native fetch | Node 18+ has built-in fetch. node-fetch is no longer needed. |
| **got** | ky, ofetch, native fetch | got is Node-only and large. ky/ofetch are universal and lighter. |
| **superagent** | ky, ofetch, native fetch | Superagent is legacy. Any modern alternative is better. |
| **request** | ky, ofetch, native fetch | request is DEPRECATED (since 2020). Immediate migration required. |

### ORMs & Database

| Current | Alternatives | Rationale |
|---------|-------------|-----------|
| **sequelize** | prisma, drizzle | Sequelize is legacy-feeling, poor TypeScript support. Prisma for schema-first DX. Drizzle for SQL-first with full type safety. |
| **typeorm** | prisma, drizzle | TypeORM has persistent bugs and slow maintenance. Drizzle is the SQL-first alternative. Prisma for schema-first. |
| **mongoose** | prisma (with MongoDB), mongoDB native driver | Prisma added MongoDB support. For new projects, Prisma's type safety is better. For performance-critical code, native driver. |
| **knex** | drizzle, kysely | Knex is a query builder — Drizzle and Kysely offer the same with full TypeScript type inference. |
| **prisma** | drizzle | Drizzle is gaining fast: lighter, SQL-closer, no engine binary. Prisma is still excellent — EVALUATE only if Prisma's cold starts or binary size are pain points. |

### Validation

| Current | Alternatives | Rationale |
|---------|-------------|-----------|
| **joi** | zod, valibot | Zod: TypeScript-first, infers types from schemas. Valibot: tree-shakeable, smallest bundle. Joi doesn't infer TS types natively. |
| **yup** | zod, valibot | Zod has better TS inference and larger ecosystem. Valibot for bundle-size sensitive apps. |
| **ajv** | zod, typebox | AJV is great for JSON Schema validation. Zod for TypeScript-native schemas. TypeBox bridges both (generates JSON Schema + TS types). |
| **class-validator** | zod, valibot | class-validator requires decorators and reflect-metadata. Zod is simpler and more composable. |

### Authentication

| Current | Alternatives | Rationale |
|---------|-------------|-----------|
| **passport** | auth.js (next-auth), lucia, better-auth, clerk | Passport is callback-based and aging. Auth.js for Next.js/SvelteKit. Lucia for lightweight roll-your-own. Clerk/Auth0 for managed. better-auth is the rising star — full-featured, self-hosted. |
| **jsonwebtoken** | jose | jose is the modern JWT library — Web Crypto API based, edge-compatible, actively maintained. jsonwebtoken uses Node crypto only. |

### Utilities

| Current | Alternatives | Rationale |
|---------|-------------|-----------|
| **lodash** | native JS, es-toolkit, radash | ES2020+ covers most lodash use cases (optional chaining, nullish coalescing, Array.flat, Object.entries). es-toolkit: modern lodash replacement, tree-shakeable, 2-3x faster. |
| **moment** | dayjs, date-fns, temporal api | Moment entered maintenance mode in Sept 2020 — maintainers announced no new features but still issue security fixes. Not technically deprecated, but the maintainers themselves recommend alternatives for new projects. dayjs is API-compatible at 2KB (vs 72KB). date-fns for tree-shaking. Temporal API is the future standard. |
| **underscore** | native JS, es-toolkit | Underscore is legacy lodash. Native JS replaces nearly all use cases. |
| **uuid** | crypto.randomUUID(), nanoid | Node 19+ and all browsers have crypto.randomUUID(). nanoid for shorter, URL-safe IDs. |
| **chalk** | picocolors, yoctocolors | picocolors: 14x smaller, 2x faster. yoctocolors: even smaller. Both cover 99% of chalk use cases. |
| **commander** | citty, cleye, yargs | citty (from unjs): modern, composable CLI framework. cleye: type-safe, zero-dep. |
| **dotenv** | native --env-file flag | Node 20.6+ supports `--env-file .env` natively. dotenv is no longer needed for Node 20+. |

### Monorepo Tools

| Current | Alternatives | Rationale |
|---------|-------------|-----------|
| **lerna** | turborepo, nx, pnpm workspaces | Lerna was revived by Nx team but Turborepo (Vercel) is simpler for most monorepos. pnpm workspaces for basic needs. |
| **nx** | turborepo | Nx is powerful but complex. Turborepo covers 80% of use cases with less config. Nx better for enterprise scale. |

---

## Python Ecosystem

### Web Frameworks

| Current | Alternatives | Rationale |
|---------|-------------|-----------|
| **django** | fastapi, litestar, django-ninja | FastAPI for API-first services (async, auto-docs, Pydantic). Litestar: FastAPI alternative with better DI. django-ninja: add FastAPI-style to existing Django. Django itself is fine for full-stack apps — don't switch blindly. |
| **flask** | fastapi, litestar, quart | Flask lacks async, auto-docs, and type validation. FastAPI covers all three. Quart is async Flask (same API). |
| **tornado** | fastapi, starlette | Tornado's async model is pre-asyncio. FastAPI/Starlette use modern asyncio. |
| **bottle** | fastapi, flask | Bottle is single-file micro — FastAPI is equally simple but with auto-docs and validation. |
| **aiohttp (server)** | fastapi, starlette | aiohttp is lower-level. FastAPI provides the same async performance with better DX. |

### HTTP Clients

| Current | Alternatives | Rationale |
|---------|-------------|-----------|
| **requests** | httpx | httpx: async support, HTTP/2, same API as requests, actively maintained. requests is sync-only. |
| **urllib3** | httpx | httpx provides higher-level API with async support. urllib3 is low-level and rarely needed directly. |
| **aiohttp (client)** | httpx | httpx supports both sync and async. One library instead of requests + aiohttp. |

### Testing

| Current | Alternatives | Rationale |
|---------|-------------|-----------|
| **unittest** | pytest | pytest: less boilerplate, better output, fixture system, massive plugin ecosystem. Industry standard. |
| **nose / nose2** | pytest | nose is dead. nose2 is on life support. pytest is the universal standard. |
| **mock (standalone)** | unittest.mock (stdlib), pytest-mock | The standalone mock library was merged into stdlib as unittest.mock in Python 3.3. Use pytest-mock for cleaner pytest integration. |

### Data Processing

| Current | Alternatives | Rationale |
|---------|-------------|-----------|
| **pandas** | polars | Polars: 5-50x faster, Rust-based, lazy evaluation, better memory efficiency. API is different but learnable. pandas is fine for small data/quick scripts — Polars shines at scale. |
| **numpy (for tabular)** | polars, pandas | If using numpy for tabular data manipulation, Polars is purpose-built for it. Keep numpy for numerical/scientific computing. |
| **csv (stdlib)** | polars, pandas | The csv module is fine for small files. Polars for anything performance-sensitive. |

### Linting, Formatting & Type Checking

| Current | Alternatives | Rationale |
|---------|-------------|-----------|
| **pylint** | ruff | Ruff: 10-100x faster (Rust), replaces pylint + flake8 + isort + pycodestyle + pydocstyle + pyflakes + many more. Single tool. |
| **flake8** | ruff | Ruff implements all flake8 rules and plugins. Direct replacement. |
| **black** | ruff format | Ruff 0.1.2+ includes a formatter (ruff format) that's Black-compatible and 30x faster. |
| **isort** | ruff | Ruff includes isort rules (I001, I002). No separate tool needed. |
| **autopep8** | ruff format | autopep8 is minimal. Ruff format is faster and more comprehensive. |
| **yapf** | ruff format, black | yapf is Google's formatter — less community adoption. Ruff format or Black are standards. |
| **pycodestyle** | ruff | Ruff subsumes pycodestyle entirely. |
| **pyflakes** | ruff | Ruff subsumes pyflakes entirely. |
| **mypy** | pyright, basedpyright | Pyright: faster (especially in large codebases), better IDE integration, maintained by Microsoft. basedpyright: community fork with stricter defaults. mypy is still solid — EVALUATE if you experience slow type checking. |
| **pyre** | pyright, mypy | Pyre (Meta) has lower adoption. Pyright or mypy are safer choices. |

### Packaging & Dependency Management

| Current | Alternatives | Rationale |
|---------|-------------|-----------|
| **pip + requirements.txt** | uv | uv: 10-100x faster installs, replaces pip + pip-tools + virtualenv + pyenv. Single tool from Astral (Ruff creators). |
| **poetry** | uv | uv now handles everything Poetry does (lockfiles, venvs, publishing) but dramatically faster. Poetry is still good — uv is just faster. |
| **pipenv** | uv, poetry | Pipenv has had slow releases and UX issues. uv or Poetry are better maintained. |
| **setuptools** | hatch, uv, flit | setuptools works but modern alternatives (hatch, uv) offer better DX for new projects. Keep setuptools for existing packages — migration isn't urgent. |
| **conda** | uv + pyproject.toml | For pure Python projects, uv is simpler. Keep conda if you need non-Python packages (C libs, CUDA, etc.). |
| **pyenv** | uv python install | uv can manage Python versions directly. One less tool to install. |
| **virtualenv** | uv venv | uv venv is a drop-in replacement, much faster. |
| **tox** | nox, hatch | nox uses Python for config (not ini). Hatch has built-in env management. tox is still fine — lower priority switch. |

### Async & Task Queues

| Current | Alternatives | Rationale |
|---------|-------------|-----------|
| **celery** | dramatiq, arq, taskiq | Dramatiq: simpler API, better error handling. arq: Redis-based, lightweight, async-native. Taskiq: modern async-first task framework. Celery is battle-tested but complex. |
| **rq (redis queue)** | arq, dramatiq | arq is async-native and more actively maintained. |
| **huey** | arq, dramatiq | huey is minimal — fine for simple cases. arq/dramatiq for anything larger. |

### CLI & Utilities

| Current | Alternatives | Rationale |
|---------|-------------|-----------|
| **argparse** | typer, click | Typer: type-hint-based CLI, auto-generates help, built on Click. Click: decorator-based, widely used. argparse is verbose. |
| **click** | typer | Typer is built on Click but requires less code via type hints. Keep Click if already deeply integrated. |
| **python-dotenv** | native pydantic-settings, environs | Pydantic-settings: type-safe env loading with validation. environs: simpler alternative with type casting. |
| **PyYAML** | ruamel.yaml, pyyaml (keep) | ruamel.yaml preserves comments and formatting on round-trip. PyYAML is fine for read-only use. |
