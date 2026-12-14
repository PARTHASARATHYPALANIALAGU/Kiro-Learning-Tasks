# Kiro Learning — Spec-Driven Development Showcase

A progression of hands-on labs demonstrating **Kiro** workflows—from a rapid single-file prototype to steering docs, spec-driven full-stack migration, and agentic automation with hooks, custom skills, and MCP integration.

---

## Learning Journey & Repository Structure

| Lab | Project | Focus & Kiro Concepts | Tech Stack | Guide |
| :--- | :--- | :--- | :--- | :--- |
| **Lab 1** | **TasKiro (Prototype)** | Rapid UI prototyping in a single HTML file | HTML5, Tailwind CSS (CDN), Lucide Icons, Vanilla JS (`localStorage`) | [Lab 1 README](./Lab%201%20task/README.md) |
| **Lab 3** | **TasKiro (Steering & Specs)** | Project steering (`product.md`, `structure.md`, `tech.md`) & Spec-Driven Development (`requirements.md`, `design.md`, `tasks.md`) | Kiro `.kiro/steering` & `.kiro/specs`, HTML5 baseline | [Lab 3 README](./Lab%203%20task/README.md) |
| **Lab 4** | **TasKiro (Full-Stack Migration)** | Implementing Kiro specs into a full-stack application with auth & persistence | Bun, React 19, Tailwind v4, shadcn/ui, ElysiaJS, `bun:sqlite`, JWT | [Lab 4 README](./Lab%204%20task/README.en.md) |
| **Lab 5** | **DailyFlow** | End-to-end Kiro engineering: Specs, Steering, Hooks (`jsdoc-generator`, `tasks-sync`, `ts-validator`), Custom Skills (`scaffold-module`), & MCP (`filesystem`) | npm Workspaces, Express, TypeScript, `better-sqlite3`, React 18, Vite, Vitest | [Lab 5 README](./Lab%205%20task/README.md) |

---

## Quick Start by Lab

### Lab 1 — TasKiro Prototype
No build tools required. Open `Lab 1 task/index.html` directly in any modern browser.

### Lab 3 — TasKiro Steering & Specs
Inspect the Kiro specification and steering artifacts under `Lab 3 task/.kiro/`:
- `.kiro/steering/` — Product, architecture structure, and tech-stack guidelines
- `.kiro/specs/taskiro-fullstack-migration/` — Requirements, design architecture, and implementation task breakdown

### Lab 4 — TasKiro Full-Stack (Bun)
> **Prerequisite:** [Bun](https://bun.sh/) installed.

```powershell
cd "Lab 4 task/taskiro"
bun install
bun run dev
```

Open `http://localhost:3000`. Demo credentials seeded automatically on first run:
- **Email:** `ana@taskiro.app`
- **Password:** `taskiro123`

### Lab 5 — DailyFlow Monorepo (Node.js + npm Workspaces)
> **Prerequisites:** Node.js `v18+` and npm `v9+`.

```powershell
cd "Lab 5 task"
npm install
npm run dev
```

- **Frontend (Vite + React):** `http://localhost:5173`
- **API Server (Express + SQLite):** `http://localhost:3000` (`/api/v1`)

Useful scripts inside `Lab 5 task/`:
- `npm run test` — Run Vitest test suites
- `npm run type-check` — Type-check all workspaces
- `npm run lint` — Run ESLint across `.ts`/`.tsx` files
- `npm run build` — Build API and Web packages

---

## Kiro Features Covered Across Labs

- **Steering Files (`.kiro/steering/`)**: Persistent product, tech-stack, structure, and coding-standards context.
- **Spec-Driven Development (`.kiro/specs/`)**: Structured `requirements.md` → `design.md` → `tasks.md` workflow.
- **Agent Hooks (`.kiro/hooks/`)**: Automated quality checks and sync hooks (`jsdoc-generator`, `tasks-sync`, `ts-validator`).
- **Custom Skills (`.kiro/skills/`)**: Reusable scaffolding instructions (`scaffold-module.md`).
- **MCP Integration (`.kiro/settings/mcp.json`)**: Filesystem MCP server integration for exporting workspace data to `./exports`.

---

## Repository Notes

- Local SQLite databases (`*.db`, `*.sqlite*`), `node_modules/`, `dist/`, `.env*`, archives (`*.zip`), and generated export JSONs are excluded via `.gitignore` and recreated automatically on app startup.

