# React Scaffolder — GitHub Copilot Agent

An interactive GitHub Copilot agent that scaffolds production-ready React applications through guided setup. It asks structured questions upfront, then builds your project step-by-step with full progress tracking.

---

## Prerequisites

- **VS Code** with the [GitHub Copilot](https://marketplace.visualstudio.com/items?itemName=GitHub.copilot) and [GitHub Copilot Chat](https://marketplace.visualstudio.com/items?itemName=GitHub.copilot-chat) extensions installed
- A GitHub Copilot subscription (Individual, Business, or Enterprise)
- **Node.js** (v18 or later) installed and available on your `PATH`
- Optionally: **Bun** or **pnpm** if you intend to use those package managers

---

## Loading the Agent

The agent is defined in `.github/agents/react-scaffolder.agent.md`. VS Code picks up `.agent.md` files automatically from the `.github/agents/` folder in your workspace.

1. Open this repository as a workspace in VS Code.
2. Open the Copilot Chat panel (`⌃⌘I` / `Ctrl+Alt+I`, or click the chat icon in the Activity Bar).
3. In the chat input, select the agent by typing `@` and choosing **React Scaffolder** from the list, or type it directly:

   ```
   @React Scaffolder start
   ```

   You can also describe what you want to build:

   ```
   @React Scaffolder Create a React app for a task manager
   ```

---

## How It Works

The agent runs in three phases:

### Phase 1 — Requirements Gathering

The agent presents **15 questions in a single interactive prompt** covering every aspect of your project. Answer them all before the agent begins any work:

| # | Topic | Choices |
|---|-------|---------|
| 1 | Project name | Free text (kebab-case) |
| 2 | JavaScript runtime | Node · Bun · Deno |
| 3 | Package manager | npm · yarn · pnpm · bun |
| 4 | Build tool / framework | Vite · Next.js (App Router) · Next.js (Pages Router) · Remix · Create React App |
| 5 | Language | JavaScript · TypeScript |
| 6 | TypeScript strictness *(TS only)* | Strict · Default · Relaxed |
| 7 | CSS strategy *(multi-select)* | Tailwind CSS · CSS Modules · Sass/SCSS · styled-components · Emotion · Vanilla CSS |
| 8 | Component library | shadcn/ui · MUI · Chakra UI · Ant Design · Radix UI · Mantine · None |
| 9 | State management | Zustand · Redux Toolkit · Jotai · Recoil · Context API · None |
| 10 | Data fetching | TanStack Query · SWR · RTK Query · Axios · Fetch API · None |
| 11 | Routing | React Router · TanStack Router · Built-in · None |
| 12 | Testing *(multi-select)* | Vitest · Jest · React Testing Library · Playwright · Cypress · None |
| 13 | Code quality *(multi-select)* | ESLint · Prettier · Biome · None |
| 14 | Git init | Yes · No |
| 15 | Additional features *(multi-select)* | `.env` files · Path aliases (`@/`) · Docker · GitHub Actions CI · Husky pre-commit hooks · None |

After you answer, the agent summarises your configuration and asks for confirmation before writing a single file.

### Phase 2 — Scaffolding

Once confirmed, the agent creates a **todo list** (visible in the chat) and works through up to 23 steps:

1. Initialize project (Vite / Next.js / Remix / CRA)
2. Install production dependencies
3. Install dev dependencies
4. Configure TypeScript
5. Configure path aliases
6. Configure CSS / styling
7. Configure component library
8. Configure state management
9. Configure data fetching
10. Configure routing
11. Configure ESLint
12. Configure Prettier / Biome
13. Configure testing frameworks
14. Set up folder structure (`components/`, `hooks/`, `lib/`, `pages/`, `services/`, `store/`, `styles/`, `types/`, `utils/`)
15. Clean up boilerplate
16. Create a working **Hello World** app
17. Set up `.env` / `.env.example`
18. Initialize Git
19. Set up Husky pre-commit hooks
20. Set up GitHub Actions CI
21. Set up Docker
22. Write `README.md`
23. Final verification

Each step is marked **in-progress** before it starts and **completed** immediately after — you can watch progress in real time.

### Phase 3 — Verification

After all steps finish, the agent:

- Checks for TypeScript and lint errors
- Starts the dev server to confirm it runs
- Provides a summary of everything created
- Suggests logical next steps

---

## Output

A fully working React project is created in your workspace containing:

- Configured toolchain (build tool, TS, linting, formatting, testing)
- Scalable folder structure
- A working Hello World app that demonstrates routing, styling, state, and data fetching (based on your selections)
- `README.md` with install, dev, build, and test commands
- All config files with inline comments explaining key decisions

---

## Example Session

```
@React Scaffolder Create a task manager app
```

1. Agent shows 15 questions — you fill them in.
2. Agent prints a configuration summary and asks: *"Proceed with this configuration?"*
3. You confirm.
4. Agent creates the todo list and begins scaffolding, updating each item as it goes.
5. Dev server starts, zero errors. Agent provides a summary and next-step suggestions.

---

## Troubleshooting

| Problem | Solution |
|---------|----------|
| `@React Scaffolder` doesn't appear in the agent list | Ensure the file is saved at `.github/agents/react-scaffolder.agent.md` and the workspace is open in VS Code |
| Agent can't run terminal commands | Check that your Copilot plan supports agent tool use (requires Copilot Individual or higher with agent mode enabled) |
| `npm create vite@latest` fails | Ensure Node.js ≥ 18 is on your `PATH` (`node -v`) |
| Package install fails for Bun | Install Bun: `curl -fsSL https://bun.sh/install \| bash` |
| TypeScript errors after scaffold | The agent will surface and fix these during the verification step — if it misses any, re-invoke and describe the error |

---

## Agent Metadata

| Field | Value |
|-------|-------|
| File | `.github/agents/react-scaffolder.agent.md` |
| Model | Claude Haiku 4.5 (Copilot) |
| Tools | vscode, execute, todo, runSubagent, read, search, edit, web |
