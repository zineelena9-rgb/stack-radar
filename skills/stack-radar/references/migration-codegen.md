# Migration Code Generation

When Stack Radar recommends a SWITCH, generate a **preview migration** showing the user exactly what their code would look like after switching. This is not a full migration — it's a proof-of-concept that demonstrates feasibility and reduces fear of switching.

---

## Rules

1. **Preview only** — Generate migration code as a DIFF or code block the user can review. Never auto-apply changes.
2. **Pick 2-3 representative files** — Don't try to migrate the entire codebase. Show the pattern on a small sample.
3. **Include config files** — Always generate the replacement config (vitest.config.ts, biome.json, etc.)
4. **Show package.json diff** — Show which deps to remove and add
5. **Be honest about gaps** — If the migration has edge cases you can't auto-convert, say so

---

## Migration Templates by Tool Switch

### Jest → Vitest

**New config file: `vitest.config.ts`**
```typescript
import { defineConfig } from 'vitest/config'
import react from '@vitejs/plugin-react'

export default defineConfig({
  plugins: [react()],
  test: {
    environment: 'jsdom',
    globals: true,
    setupFiles: ['./vitest.setup.ts'],
    css: true,
    alias: {
      '@/': new URL('./src/', import.meta.url).pathname,
    },
  },
})
```

**Setup file: `vitest.setup.ts`**
```typescript
import '@testing-library/jest-dom/vitest'
```

**Test file changes:**
```diff
- import { describe, it, expect, jest } from '@jest/globals'
+ // No import needed — globals: true in vitest config
+ // vi replaces jest for mocking:
+ // jest.fn() → vi.fn()
+ // jest.mock() → vi.mock()
+ // jest.spyOn() → vi.spyOn()
```

**package.json changes:**
```diff
  "scripts": {
-   "test": "jest --coverage",
+   "test": "vitest run --coverage",
+   "test:watch": "vitest",
  },
  "dependencies": { ... },
  "devDependencies": {
-   "jest": "29.7.0",
-   "@testing-library/jest-dom": "6.4.2",
-   "ts-jest": "29.1.2",
-   "babel-jest": "29.7.0",
-   "@babel/core": "7.23.9",
-   "@babel/preset-env": "7.23.9",
-   "@babel/preset-typescript": "7.23.3",
+   "vitest": "^3.0.0",
+   "@testing-library/jest-dom": "6.4.2",
+   "@vitejs/plugin-react": "^4.0.0",
+   "@vitest/coverage-v8": "^3.0.0",
  }
```

**Files to delete:**
- `jest.config.ts` (or `.js`)
- `.babelrc` / `babel.config.*` (if only used for Jest)

---

### ESLint + Prettier → Biome

**New config file: `biome.json`**
```json
{
  "$schema": "https://biomejs.dev/schemas/1.9.0/schema.json",
  "organizeImports": {
    "enabled": true
  },
  "formatter": {
    "enabled": true,
    "indentStyle": "space",
    "indentWidth": 2,
    "lineWidth": 100
  },
  "linter": {
    "enabled": true,
    "rules": {
      "recommended": true,
      "correctness": {
        "noUnusedVariables": "error",
        "noUnusedImports": "error"
      },
      "suspicious": {
        "noExplicitAny": "warn"
      }
    }
  },
  "javascript": {
    "formatter": {
      "quoteStyle": "single",
      "semicolons": "asNeeded",
      "trailingCommas": "all"
    }
  }
}
```

**package.json changes:**
```diff
  "scripts": {
-   "lint": "eslint . --ext .ts,.tsx",
-   "format": "prettier --write .",
+   "lint": "biome check .",
+   "format": "biome format --write .",
+   "lint:fix": "biome check --fix .",
  },
  "devDependencies": {
-   "eslint": "8.56.0",
-   "eslint-config-next": "14.1.0",
-   "@typescript-eslint/eslint-plugin": "6.21.0",
-   "@typescript-eslint/parser": "6.21.0",
-   "prettier": "3.2.5",
+   "@biomejs/biome": "^1.9.0",
  }
```

**Files to delete:**
- `.eslintrc.json` / `.eslintrc.*` / `eslint.config.*`
- `.prettierrc` / `.prettierrc.*`
- `.prettierignore`

**Note:** For Next.js projects, keep `eslint-config-next` or add the equivalent Biome rules for Next.js-specific linting (image imports, link components). Biome covers most but not all Next.js-specific rules.

---

### Moment.js → dayjs

**Import changes:**
```diff
- import moment from 'moment'
+ import dayjs from 'dayjs'

// Most methods are identical:
- moment().format('YYYY-MM-DD')
+ dayjs().format('YYYY-MM-DD')

- moment('2024-01-15').add(7, 'days')
+ dayjs('2024-01-15').add(7, 'days')

- moment().startOf('month')
+ dayjs().startOf('month')

- moment.duration(5, 'minutes').humanize()
+ // Requires plugin:
+ import relativeTime from 'dayjs/plugin/relativeTime'
+ dayjs.extend(relativeTime)
+ dayjs().to(dayjs().add(5, 'minutes'))
```

**Common plugins needed:**
```typescript
// Add to a dayjs setup file (e.g., lib/dayjs.ts)
import dayjs from 'dayjs'
import relativeTime from 'dayjs/plugin/relativeTime'
import utc from 'dayjs/plugin/utc'
import timezone from 'dayjs/plugin/timezone'
import customParseFormat from 'dayjs/plugin/customParseFormat'
import isBetween from 'dayjs/plugin/isBetween'

dayjs.extend(relativeTime)
dayjs.extend(utc)
dayjs.extend(timezone)
dayjs.extend(customParseFormat)
dayjs.extend(isBetween)

export default dayjs
```

**package.json changes:**
```diff
  "dependencies": {
-   "moment": "2.30.1",
+   "dayjs": "^1.11.0",
  }
```

---

### Cypress → Playwright

**New config: `playwright.config.ts`**
```typescript
import { defineConfig, devices } from '@playwright/test'

export default defineConfig({
  testDir: './e2e',
  fullyParallel: true,
  retries: process.env.CI ? 2 : 0,
  workers: process.env.CI ? 1 : undefined,
  reporter: 'html',
  use: {
    baseURL: 'http://localhost:3000',
    trace: 'on-first-retry',
  },
  projects: [
    { name: 'chromium', use: { ...devices['Desktop Chrome'] } },
    { name: 'firefox', use: { ...devices['Desktop Firefox'] } },
    { name: 'webkit', use: { ...devices['Desktop Safari'] } },
  ],
  webServer: {
    command: 'npm run dev',
    url: 'http://localhost:3000',
    reuseExistingServer: !process.env.CI,
  },
})
```

**Test conversion pattern:**
```diff
- // Cypress
- describe('Login', () => {
-   it('should login successfully', () => {
-     cy.visit('/login')
-     cy.get('[data-testid="email"]').type('user@example.com')
-     cy.get('[data-testid="password"]').type('password123')
-     cy.get('[data-testid="submit"]').click()
-     cy.url().should('include', '/dashboard')
-   })
- })

+ // Playwright
+ import { test, expect } from '@playwright/test'
+
+ test('should login successfully', async ({ page }) => {
+   await page.goto('/login')
+   await page.getByTestId('email').fill('user@example.com')
+   await page.getByTestId('password').fill('password123')
+   await page.getByTestId('submit').click()
+   await expect(page).toHaveURL(/dashboard/)
+ })
```

**⚠️ Behavior difference:** Cypress `.type()` simulates individual keystrokes (triggers keydown/keyup events). Playwright `.fill()` sets the value directly (faster but skips keyboard events). If tests rely on keystroke-triggered behavior (debounce, autocomplete, input masks), use `page.getByTestId('email').pressSequentially('user@example.com')` instead of `.fill()`.

**Also note:** Cypress `cy.intercept()` for mocking network requests becomes `page.route()` in Playwright. The API is different — review any request mocking in your tests.

**package.json changes:**
```diff
  "scripts": {
-   "test:e2e": "cypress run",
+   "test:e2e": "playwright test",
  },
  "devDependencies": {
-   "cypress": "13.6.4",
+   "@playwright/test": "^1.50.0",
  }
```

---

### Yup → Zod

**Schema conversion:**
```diff
- import * as yup from 'yup'
-
- const userSchema = yup.object({
-   name: yup.string().required('Name is required'),
-   email: yup.string().email('Invalid email').required(),
-   age: yup.number().positive().integer().min(18),
-   role: yup.string().oneOf(['admin', 'user']),
- })
-
- type User = yup.InferType<typeof userSchema>

+ import { z } from 'zod'
+
+ const userSchema = z.object({
+   name: z.string().min(1, 'Name is required'),
+   email: z.string().email('Invalid email'),
+   age: z.number().positive().int().min(18),
+   role: z.enum(['admin', 'user']),
+ })
+
+ type User = z.infer<typeof userSchema>
+ // ^ TypeScript type is automatically inferred — no manual type definition needed
```

---

### jsonwebtoken → jose

```diff
- import jwt from 'jsonwebtoken'
-
- // Sign
- const token = jwt.sign({ userId: 123 }, process.env.JWT_SECRET, {
-   expiresIn: '1h',
- })
-
- // Verify
- const decoded = jwt.verify(token, process.env.JWT_SECRET)

+ import { SignJWT, jwtVerify } from 'jose'
+
+ const secret = new TextEncoder().encode(process.env.JWT_SECRET)
+
+ // Sign (async)
+ const token = await new SignJWT({ userId: 123 })
+   .setProtectedHeader({ alg: 'HS256' })
+   .setExpirationTime('1h')
+   .sign(secret)
+
+ // Verify (async)
+ const { payload } = await jwtVerify(token, secret)
```

---

### node-fetch → native fetch

```diff
- import fetch from 'node-fetch'
-
- const response = await fetch('https://api.example.com/data')

+ // No import needed — global fetch available in Node 18+
+ const response = await fetch('https://api.example.com/data')
```

Remove from package.json: `"node-fetch": "3.3.2"`

---

## How to Generate Migration Code

When generating migration previews:

1. **Read the user's actual config files** — don't generate generic templates. Map their ESLint rules to Biome equivalents, their Jest config to Vitest config, etc.
2. **Read 2-3 actual test/component files** — convert THEIR code, not generic examples
3. **Present as a diff** — show exactly what changes, with `-` (remove) and `+` (add) lines
4. **Always show the package.json diff** — this is the actionable first step
5. **List files to delete** — users forget to clean up old config files
6. **Note what WON'T auto-convert** — custom plugins, complex configurations, edge cases

### Presentation Format:

```
## Migration Preview: [Current] → [Alternative]

### Step 1: Update package.json
[show diff]

### Step 2: Replace config
[show new config file based on their current settings]

### Step 3: Convert files (showing 2 examples)
[show actual file diffs from their codebase]

### Step 4: Clean up
Delete: [list of files to remove]

### ⚠️ Manual review needed:
- [List any edge cases that need human judgment]
```
