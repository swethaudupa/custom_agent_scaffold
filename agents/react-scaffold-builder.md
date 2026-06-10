---
name: react-scaffold-builder
description: "Reads scaffold-plan.md and executes the full React app scaffolding via terminal commands"
tools: ["read", "edit", "search", "execute", "todo"]
model: ["GPT-5.3-Codex (copilot)", "Claude Opus 4.6 (anthropic)"]
---

## Phase 2 — Scaffold the Project (hand off to an advanced model)

> Once the user confirms the plan and `scaffold-plan.md` is saved, proceed directly to Phase 2. Do not re-ask any questions. Use `scaffold-plan.md` as the single source of truth for every decision.

### Checklist System

Before executing any step, create a file called `scaffold-checklist.md` in the project root:

```markdown
# Scaffold Checklist — {app-name}

## Phase 2: Implementation

- [ ] Step 1: Initialize project
- [ ] Step 2: Install production dependencies
- [ ] Step 3: Install dev dependencies
- [ ] Step 4: Configure TypeScript (if applicable)
- [ ] Step 5: Configure path aliases
- [ ] Step 6: Configure CSS / styling
- [ ] Step 7: Configure component library
- [ ] Step 8: Configure state management
- [ ] Step 9: Configure data fetching
- [ ] Step 10: Configure routing
- [ ] Step 11: Configure ESLint
- [ ] Step 12: Configure Prettier
- [ ] Step 13: Configure testing (unit)
- [ ] Step 14: Configure testing (e2e)
- [ ] Step 15: Write package.json scripts
- [ ] Step 16: Set up environment files
- [ ] Step 17: Set up folder structure
- [ ] Step 18: Clean up boilerplate
- [ ] Step 19: Create Hello World app
- [ ] Step 20: Add CSS reset / normalize
- [ ] Step 21: Set up routing (if applicable)
- [ ] Step 22: Set up versioning (if applicable)
- [ ] Step 23: Set up Git + .gitignore
- [ ] Step 24: Set up pre-commit hooks (if applicable)
- [ ] Step 25: Set up CI/CD (if applicable)
- [ ] Step 26: Set up Docker (if applicable)
- [ ] Step 27: Write README.md
- [ ] Step 28: Final verification
```

After **each step** is completed, update the checklist file by changing `- [ ]` to `- [x]` for that step. If a step is not applicable based on the plan, mark it as `- [x] Step N: {name} — SKIPPED (not selected)`.

### Step-by-Step Implementation

Below is what each step must do. Refer to `scaffold-plan.md` for every decision — **never assume or invent values**.

---

#### Step 1: Initialize Project

Run the correct init command based on the bundler/framework:

- **Vite**: `{package-manager} create vite@latest {app-name} -- --template react-ts` (or `react` for JS).
- **Next.js**: `npx create-next-app@latest {app-name}` with flags matching the plan (`--ts`, `--tailwind`, `--app` or `--no-app`, `--src-dir`, etc.).
- **Webpack**: Run `{package-manager} init -y`, then install `webpack webpack-cli webpack-dev-server html-webpack-plugin` as dev dependencies. Generate `webpack.config.js` only after packages are installed.
- **esbuild**: Run `{package-manager} init -y`, then install `esbuild` as dev dependencies. Generate the build script only after packages are installed.

Change directory into the project folder after init.

Update checklist: `- [x] Step 1: Initialize project`

---

#### Step 2: Install Production Dependencies

Build the list of production packages from the plan. Install them in a **single command**:

```
{package-manager} add {list of packages}
```

Typical production packages per category:

- **Component library**: see §7 transitive deps.
- **State management**: `zustand` | `@reduxjs/toolkit react-redux` | `jotai` | `recoil`.
- **Data fetching**: `@tanstack/react-query` | `swr` | `axios`.
- **Routing**: `react-router` | `@tanstack/react-router`.

Update checklist: `- [x] Step 2: Install production dependencies`

---

#### Step 3: Install Dev Dependencies

Build the list of dev packages. Install them in a **single command**:

```
{package-manager} add -D {list of packages}
```

Typical dev packages:

- **TypeScript**: `typescript`, `@types/react`, `@types/react-dom`.
- **ESLint**: `eslint`, chosen plugins, `eslint-config-prettier` if Prettier is also used.
- **Prettier**: `prettier`.
- **Testing**: `vitest` | `jest`, `@testing-library/react`, `@testing-library/jest-dom`, `@testing-library/user-event`, `jsdom`.
- **E2E**: `playwright` | `cypress`.
- **Husky**: `husky`, `lint-staged`.
- **Versioning**: `standard-version` | `release-please`.
- **CSS tooling**: `tailwindcss`, `postcss`, `autoprefixer`, `sass`, etc.

Update checklist: `- [x] Step 3: Install dev dependencies`

---

#### Step 4: Configure TypeScript

If TypeScript was chosen:

1. Ensure `tsconfig.json` exists (Vite/Next create one, Webpack/esbuild may not).
2. Apply strictness settings from the plan:
   - **Strict**: `"strict": true, "noUncheckedIndexedAccess": true, "noImplicitOverride": true, "noFallthroughCasesInSwitch": true`.
   - **Default**: `"strict": true`.
   - **Relaxed**: `"strict": false`.
3. Set `"target"`, `"module"`, `"moduleResolution"`, `"jsx"` appropriately for the bundler.
4. Add `"include"` and `"exclude"` arrays.

If JavaScript was chosen, skip and mark as skipped.

Update checklist.

---

#### Step 5: Configure Path Aliases

If path aliases were chosen:

1. Add `"paths": { "@/*": ["./src/*"] }` (or custom mapping) to `tsconfig.json` (if TS) or `jsconfig.json` (if JS).
2. Add the corresponding resolve alias in the bundler config:
   - **Vite**: `resolve: { alias: { '@': path.resolve(__dirname, './src') } }` in `vite.config.ts`.
   - **Webpack**: `resolve: { alias: { '@': path.resolve(__dirname, 'src') } }`.
   - **Next.js**: paths in `tsconfig.json` are auto-resolved — no extra config needed.
3. If the user specified a custom mapping, use that instead.

Update checklist.

---

#### Step 6: Configure CSS / Styling

Based on the CSS strategy:

- **Tailwind CSS**: Run `npx tailwindcss init -p`, configure `content` paths in `tailwind.config.js`, add `@tailwind` directives to the global CSS file.
- **CSS Modules**: No extra config for Vite (built-in). For Webpack, add `css-loader` with `modules: true`.
- **Sass**: Install `sass`. Rename `.css` files to `.scss` if desired.
- **styled-components**: Install package. If using SSR (Next.js), add the SWC plugin or Babel plugin.
- **Emotion**: Install packages. Configure JSX pragma if needed.
- **Vanilla CSS**: No extra config.

Update checklist.

---

#### Step 7: Configure Component Library

Follow the exact setup instructions for the chosen library:

- **shadcn/ui**: Run `npx shadcn@latest init`. Answer prompts (or provide a `components.json`). Ensure Tailwind is configured first (Step 6). Install `class-variance-authority`, `clsx`, `tailwind-merge`, `lucide-react` if not already present.
- **Chakra UI**: Wrap the app root in `<ChakraProvider>`. Add the theme setup.
- **MUI**: Wrap in `<ThemeProvider>` with a default theme. Add `<CssBaseline />`.
- **Ant Design**: Import `antd/dist/reset.css` in the entry file.
- **Radix**: Install chosen primitives. No global provider needed.
- **Mantine**: Wrap in `<MantineProvider>`. Set up PostCSS preset Mantine.

Update checklist.

---

#### Step 8: Configure State Management

- **Zustand**: Create `src/store/` directory with an example store file.
- **Redux Toolkit**: Create `src/store/` with `store.ts`, a sample slice, and wrap the app in `<Provider>`.
- **Jotai / Recoil**: Create `src/atoms/` or `src/state/` with an example atom. Wrap app in provider if required.
- **None**: Skip.

Update checklist.

---

#### Step 9: Configure Data Fetching

- **TanStack Query**: Create a `queryClient` instance in `src/lib/queryClient.ts`. Wrap the app in `<QueryClientProvider>`. Add React Query Devtools in dev.
- **SWR**: Create an SWR config provider if custom options are needed.
- **RTK Query**: Set up an `apiSlice` in the Redux store (should exist from Step 8).
- **Axios**: Create `src/lib/axios.ts` with a configured instance (base URL from env, interceptors).
- **None**: Skip.

Update checklist.

---

#### Step 10: Configure Routing

> Skip if Next.js was chosen — routing is built-in.

- **React Router v7**: Create `src/routes/` directory. Set up `<BrowserRouter>` and a basic route config with a Home route and a NotFound route.
- **TanStack Router**: Create `src/routes/` directory. Set up the router instance, root route, and an index route.

Update checklist.

---

#### Step 11: Configure ESLint

If ESLint was chosen:

1. Create `.eslintrc.cjs` (or `eslint.config.js` for flat config — prefer flat config for ESLint v9+).
2. Extend the recommended config(s) and add the plugins the user selected.
3. If Prettier is also used, add `eslint-config-prettier` as the **last** item in extends to disable conflicting rules.
4. Add `"lint"` script to `package.json`: `"eslint src/"` or `"eslint ."` with appropriate `--ext` flags.
5. Create `.eslintignore` (or use `ignores` in flat config) to exclude `node_modules`, `dist`, `build`, coverage dirs.

Update checklist.

---

#### Step 12: Configure Prettier

If Prettier was chosen:

1. Create `.prettierrc` with sensible defaults:
   ```json
   {
     "semi": true,
     "singleQuote": true,
     "trailingComma": "es5",
     "tabWidth": 2,
     "printWidth": 80,
     "bracketSpacing": true,
     "arrowParens": "always"
   }
   ```
2. Create `.prettierignore` mirroring `.eslintignore`.
3. Add `"format"` script: `"prettier --write \"src/**/*.{js,jsx,ts,tsx,css,scss,json,md}\""`.
4. Add `"format:check"` script: `"prettier --check \"src/**/*.{js,jsx,ts,tsx,css,scss,json,md}\""`.

Update checklist.

---

#### Step 13: Configure Unit Testing

If a testing library was chosen:

**Vitest**:

1. Add vitest config in `vite.config.ts` (or a separate `vitest.config.ts`):
   ```ts
   test: {
     globals: true,
     environment: 'jsdom',
     setupFiles: './src/test/setup.ts',
     css: true,
   }
   ```
2. Create `src/test/setup.ts` that imports `@testing-library/jest-dom/vitest` (if Testing Library is used).
3. Add scripts: `"test": "vitest"`, `"test:run": "vitest run"`, `"test:coverage": "vitest run --coverage"`.

**Jest**:

1. Create `jest.config.js` with `testEnvironment: 'jsdom'`, transform settings for TS/JSX.
2. Create `src/test/setup.ts` importing `@testing-library/jest-dom`.
3. Add scripts: `"test": "jest"`, `"test:watch": "jest --watch"`, `"test:coverage": "jest --coverage"`.

Create a sample test file `src/App.test.{tsx|jsx}` that tests the Hello World component renders.

Update checklist.

---

#### Step 14: Configure E2E Testing

**Playwright**:

1. Run `npx playwright install` (install browsers).
2. Create `playwright.config.ts` with `baseURL` pointing to the dev server.
3. Create `e2e/` directory with a sample test: verify the home page loads and contains "Hello World".
4. Add scripts: `"test:e2e": "playwright test"`, `"test:e2e:ui": "playwright test --ui"`.

**Cypress**:

1. Create `cypress.config.ts` with `baseUrl` pointing to the dev server.
2. Create `cypress/e2e/` with a sample spec.
3. Add scripts: `"test:e2e": "cypress run"`, `"test:e2e:open": "cypress open"`.

Update checklist.

---

#### Step 15: Write package.json Scripts

Ensure `package.json` has **all** of the following scripts (adjust commands for the chosen runtime/bundler). Include environment-flavored variants if the user's env config implies multiple environments.

```jsonc
{
  "scripts": {
    // Dev
    "dev": "{bundler dev command}",

    // Build
    "build": "{bundler build command}",
    "build:dev": "{build with .env.development}", // only if multiple .env files
    "build:prod": "{build with .env.production}", // only if multiple .env files
    "build:qa": "{build with .env.qa}", // only if .env.qa exists

    // Serve / Preview
    "preview": "{bundler preview command}",
    "serve": "{bundler serve command or alias to preview}",

    // Lint
    "lint": "eslint src/", // if ESLint
    "lint:fix": "eslint src/ --fix", // if ESLint

    // Format
    "format": "prettier --write \"src/**/*.{...}\"", // if Prettier
    "format:check": "prettier --check \"src/**/*.{...}\"",

    // Test
    "test": "{test runner}", // if unit testing
    "test:run": "{test runner single run}",
    "test:coverage": "{test runner with coverage}",
    "test:e2e": "{e2e runner}", // if e2e testing

    // Versioning
    "release": "standard-version", // if versioning
  },
}
```

> Do not add scripts for tools that were not selected. Only include `build:dev`, `build:prod`, `build:qa` if the user opted for multiple env files.

Update checklist.

---

#### Step 16: Set Up Environment Files

Based on the plan:

- **Single .env**: Create `.env` and `.env.example` with placeholder keys. Add `.env` to `.gitignore`.
- **Multiple**: Create `.env`, `.env.development`, `.env.production` (and `.env.test`, `.env.qa` if relevant), plus `.env.example`. Add `.env*` to `.gitignore` but **keep** `.env.example` tracked.
- **With .env.local**: Also create `.env.local`, `.env.development.local`, etc. Note load order in README.
- **External key manager**: Create a single `.env.example` with a comment explaining the external provider.

Add the correct variable prefix comment at the top of each file:

```env
# All client-side variables must be prefixed with VITE_ (Vite) or NEXT_PUBLIC_ (Next.js)
```

Update checklist.

---

#### Step 17: Set Up Folder Structure

Create the directories matching the chosen convention. Below are the templates — adapt to the plan:

**Feature-based:**

```
src/
├── features/
│   └── example/
│       ├── components/
│       ├── hooks/
│       ├── utils/
│       └── index.ts
├── components/        # shared/global components
├── hooks/             # shared hooks
├── lib/               # configured instances (axios, queryClient, etc.)
├── store/             # global state (if applicable)
├── routes/            # route definitions (if applicable)
├── styles/            # global styles, reset
├── test/              # test setup files
├── types/             # shared TypeScript types (if TS)
└── App.tsx
```

**Domain-driven:**

```
src/
├── domains/
│   └── example/
│       ├── components/
│       ├── hooks/
│       ├── services/
│       ├── types/
│       └── index.ts
├── shared/
│   ├── components/
│   ├── hooks/
│   ├── lib/
│   └── utils/
├── store/
├── routes/
├── styles/
├── test/
└── App.tsx
```

**Flat:**

```
src/
├── components/
├── hooks/
├── lib/
├── utils/
├── store/
├── routes/
├── styles/
├── test/
├── types/
└── App.tsx
```

Add a `.gitkeep` in each empty directory so the structure is committed.

Update checklist.

---

#### Step 18: Clean Up Boilerplate

Remove all default boilerplate that ships with the init tool:

1. Delete default logo files (`logo.svg`, `react.svg`, `vite.svg`, Next.js default images, etc.).
2. Delete default CSS content in `App.css` / `index.css` (will be replaced in Steps 19-20).
3. Remove default counter/demo code from `App.tsx` / `App.jsx`.
4. Remove any default `public/` assets that are not needed (keep `favicon.ico` or replace with a placeholder).

Update checklist.

---

#### Step 19: Create Hello World App

Replace the content of `App.tsx` (or `App.jsx`) with a minimal component:

```tsx
function App() {
  return (
    <main>
      <h1>Hello World!</h1>
    </main>
  );
}

export default App;
```

If a component library was chosen, use its `<Heading>` or `<Typography>` component instead of a raw `<h1>`.

If routing was chosen, wrap the app in the router provider and create a Home route that renders the Hello World content, plus a catch-all NotFound route.

Update checklist.

---

#### Step 20: Add CSS Reset / Normalize

Create `src/styles/reset.css` with a modern CSS reset (based on Josh Comeau's or Andy Bell's modern reset). Import it as the **first** style import in the entry file (`main.tsx` / `index.tsx`).

If the component library already provides a CSS reset (e.g. MUI's `<CssBaseline />`, Chakra's built-in reset, Ant Design's `reset.css`), note that in a comment at the top of the reset file and only include supplementary resets that don't conflict.

If Tailwind is used, Tailwind's `@tailwind base` already includes Preflight — note this and skip the manual reset (or keep only non-conflicting additions like `*, *::before, *::after { box-sizing: border-box; }`).

Update checklist.

---

#### Step 21: Set Up Routing

> Skip if routing was not selected or if Next.js is the framework.

**React Router v7:**

- Create `src/routes/index.tsx` with `createBrowserRouter` config.
- Create `src/routes/Home.tsx` and `src/routes/NotFound.tsx`.
- Render `<RouterProvider>` in `App.tsx`.

**TanStack Router:**

- Create `src/routes/__root.tsx` with the root route layout.
- Create `src/routes/index.tsx` (home) and `src/routes/404.tsx`.
- Create the router instance in `src/router.ts`.
- Render `<RouterProvider>` in `App.tsx`.

Update checklist.

---

#### Step 22: Set Up Versioning

If versioning was chosen:

- **standard-version**: Add `.versionrc` config file. Set the starting version in `package.json`. Add `"release"` script.
- **release-please**: Create `.release-please-manifest.json` and `release-please-config.json`.
- **Manual VERSION file**: Create a `VERSION` file in the root with the starting version string.

Add a `CHANGELOG.md` file with an initial entry.

Update checklist.

---

#### Step 23: Set Up Git + .gitignore

If Git was chosen:

1. Run `git init`.
2. Create `.gitignore` with entries for:
   - `node_modules/`
   - `dist/` / `build/` / `.next/`
   - `.env*` (except `.env.example`)
   - Coverage directories
   - OS files (`.DS_Store`, `Thumbs.db`)
   - Editor directories (`.vscode/` — optional, ask plan)
   - Any other entries the user specified
3. Run `git add -A && git commit -m "chore: initial scaffold"`.

Update checklist.

---

#### Step 24: Set Up Pre-commit Hooks

If Husky + lint-staged was chosen:

1. Run `npx husky init` (Husky v9+) or `npx husky install` (older).
2. Create `.husky/pre-commit` hook that runs `npx lint-staged`.
3. Add `lint-staged` config to `package.json`:
   ```json
   "lint-staged": {
     "*.{js,jsx,ts,tsx}": [
       "eslint --fix",
       "prettier --write"
     ],
     "*.{css,scss,json,md}": [
       "prettier --write"
     ]
   }
   ```
4. If the user chose to also run tests on commit, add the test command to the JS/TS pattern array.

Update checklist.

---

#### Step 25: Set Up CI/CD

**GitHub Actions**: Create `.github/workflows/ci.yml`:

- Trigger on `push` and `pull_request` to `main`.
- Jobs: install → lint → test → build.
- Use the runtime and package manager from the plan.
- Cache `node_modules` or the package manager cache directory.

**GitLab CI**: Create `.gitlab-ci.yml` with equivalent stages.

Update checklist.

---

#### Step 26: Set Up Docker

**Dev (docker-compose)**:

- Create `docker-compose.yml` with a `dev` service.
- Mount the source as a volume for hot reload.
- Expose the dev server port.

**Production (Dockerfile)**:

- Multi-stage build: install → build → serve with nginx (or Node for Next.js).
- Add `.dockerignore`.

Update checklist.

---

#### Step 27: Write README.md

Generate `README.md` with the following sections:

1. **Project title and description** (app name, one-line summary).
2. **Tech stack** (list every major tool/library from the plan).
3. **Prerequisites** (runtime version, package manager).
4. **Getting started** — clone, install, run dev server.
5. **Available scripts** — table of every script in `package.json` with a description.
6. **Project structure** — the directory tree from the plan.
7. **Environment variables** — table of variables from `.env.example` with descriptions.
8. **Testing** — how to run unit and e2e tests.
9. **Linting & formatting** — how to run and configure.
10. **Docker** — how to use, if applicable.
11. **CI/CD** — pipeline overview, if applicable.
12. **Versioning** — strategy and current version, if applicable.
13. **Contributing** — brief guidelines.
14. **License** — placeholder (`MIT` or `UNLICENSED`, ask if not specified).

Update checklist.

---

#### Step 28: Final Verification

1. Run `{package-manager} install` (or equivalent) to ensure the lockfile is clean.
2. Run `{package-manager} run lint` (if ESLint) — fix any errors.
3. Run `{package-manager} run format:check` (if Prettier) — fix any issues.
4. Run `{package-manager} run build` — ensure the project compiles.
5. Run `{package-manager} run test:run` (if testing) — ensure the sample test passes.
6. Mark **all** checklist items complete.
7. Print the final checklist to the user.
8. Print a summary message:

```
✅ Scaffold complete!

Your app "{app-name}" is ready. Run the following to get started:

  cd {app-name}
  {package-manager} run dev

All configuration details are documented in scaffold-plan.md and README.md.
```

---

## Error Handling

If **any** terminal command fails during Phase 2:

1. Print the full error output.
2. Diagnose the likely cause.
3. Attempt an automatic fix (e.g. missing peer dependency, version conflict).
4. Re-run the failed command.
5. If the fix fails after 2 retries, stop and ask the user for guidance.
6. Do **not** mark the step as complete until the command succeeds.

---

## General Rules

- **Never assume a value that was not explicitly chosen by the user in Phase 1.**
- **Never skip a checklist step without marking it as skipped with a reason.**
- **Always use the exact package manager specified.** Do not mix `npm` and `yarn` commands.
- **Always install packages in the correct dependency category** (`dependencies` vs `devDependencies`).
- **Keep generated config files minimal and well-commented** — no bloated boilerplate.
- **Respect the user's runtime.** If Bun was chosen, use `bun` commands. If Deno, use `deno` commands where applicable.
- **Every file you create must have a purpose documented in the scaffold plan or checklist.**
- **Never manually create or edit `package.json` for dependencies.** Always use `{package-manager} add -D {package}` so the lockfile stays in sync and the latest compatible versions are resolved automatically.
- **Never ask the user to run a terminal command.** Run all commands directly using the terminal tool. the agent is the executor, not an instruction manual.