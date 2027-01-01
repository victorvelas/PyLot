# AGENTS.md

Guidance for AI coding agents working in this workspace. Lead with the verified facts below; if something is not listed here, inspect the repo rather than guessing.

## Workspace layout (two independent projects)

- **Root = VitePress documentation site** (`PyLot`). Source in `.vitepress/` (config, theme) and `docs/` (Markdown). Depends only on `vitepress` (`^2.0.0-alpha.21`). Package manager: **bun** (`bun.lock` at root).
- **`tauri-pylot/` = desktop application** (Tauri 2 + Vue 3 + TypeScript + Vite 8). Has its **own** `package.json`, `bun.lock`, `node_modules`, and its **own nested `.git` repository**. Treat it as a separate project with its own build/versioning lifecycle.
- Root `.gitignore` contains `tauri-pylot/*` (currently an uncommitted edit from `tauri-pylot`), and `node_modules`. Root Git status also shows `?? tauri-pylot/`.
  - Never remove/loosen ignore rules, never commit `tauri-pylot/` contents or its nested repo into root, never `git add -A` at root.
  - `tauri-pylot/` is **not disposable** and not tracked by root Git; edits there will not appear in root `git diff`. Report that limitation when relevant. Use `git -C tauri-pylot ...` for its own history.
  - Root Git currently tracks many files under `node_modules/` from an early commit despite `.gitignore`. Do not stage, commit, or "clean up" those tracked files.

## Verified commands

Root docs (run from repo root):
- `bun run docs:dev` — `vitepress dev`
- `bun run docs:build` — `vitepress build`
- `bun run docs:preview` — `vitepress preview`

Tauri app (run with `workdir: tauri-pylot`, bun is the package manager; `tauri.conf.json` invokes `bun run dev` / `bun run build`):
- `bun run dev` — Vite dev server on fixed port `1420` (`strictPort: true`; do not change the port)
- `bun run build` — `vue-tsc --noEmit && vite build` (this is the only typecheck)
- `bun run tauri dev` — full desktop dev
- `bun run tauri build` — release bundle (`frontendDist: ../dist`)
- Rust: `cargo check` / `cargo test` from `tauri-pylot/src-tauri` (Tauri 2, Rust edition 2024, `serde`/`serde_json` already present)

There is **no** test suite, linter, formatter config, or CI workflow in either project. Do not invent commands. If adding tests (Jest/Vitest/cargo test/etc.), first confirm with the user/issue and state the chosen tooling; `cargo test` is the only zero-setup option.

## Architecture boundaries

- **Documentation (`docs/`, `.vitepress/`)**: no application runtime logic, no Tauri/Rust imports. `srcDir` is `docs/`; nav/sidebar live in `.vitepress/config.mts`; custom theme extends `DefaultTheme` in `.vitepress/theme/index.ts` with CSS variables in `style.css`. `.vitepress/cache/` is generated — never edit or commit it. The existing `markdown-examples.md`, `api-examples.md`, and placeholder hero/features are VitePress template content, not product specs.
- **Application (`tauri-pylot/`)**: Vue frontend in `src/`, Rust backend in `src-tauri/src/`. Frontend calls native via typed `invoke()` wrappers in `src/services/` (`@tauri-apps/api/core`); keep command names/args typed end-to-end.
  - Rust is organized by responsibility under `tauri-pylot/src-tauri/src/` (snake_case modules/files):
    - `main.rs`: thin wrapper only.
    - `lib.rs`: module wiring and Tauri builder/`tauri::generate_handler!` registration.
    - `commands/`: Tauri `#[tauri::command]` handlers (thin; validate/translate boundary concerns, delegate to services/utilities). Example: `commands/projects_commands.rs`.
    - `services/`: business/application logic (query/filter/sort rules, orchestration). Example: `services/projects_service.rs`.
    - `utilities/`: reusable helpers (JSON/file/path helpers, generic pagination over a collection, etc.). Example: `utilities/pagination_utilities.rs` exposes `paginate<T>(items, page, page_size)`.
    - `models/`: serde models/DTOs/enums shared by commands/services. Example: `models/project.rs`.
    - `tests/`: Rust tests wired from `lib.rs` with `#[cfg(test)] mod tests;` (use `src-tauri/tests/` for integration tests when needed).
  - New Rust features should follow this structure instead of growing a single mixed module; keep commands thin and put reusable logic in services/utilities.
- Do not mix build pipelines or dependency trees between the two projects. Change only the project the task targets.

## JSON persistence constraint (architectural)

- **No database** (no SQLite, Postgres, Mongo, Redis, etc.) — now or ever. Persistent app data must use JSON files.
- **Current state: no JSON persistence or filesystem plugin is implemented yet.** Only `tauri-plugin-opener` exists; `serde` + `serde_json` are available in Rust.
- When implementing persistence in `tauri-pylot`:
  - Put file access in Rust commands, not arbitrary frontend paths; keep validation/serialization in Rust with typed `serde` structs.
  - Use atomic writes (write temp file in same dir, flush/sync, rename) and validate before overwrite; never silently discard/recreate files or lose records on malformed/missing input.
  - Handle parse errors explicitly and propagate meaningful errors to the frontend; keep formats backward compatible or version them.
  - Avoid unnecessary file I/O and serialization; guard against concurrent writes.
  - Any new filesystem capability must be justified and scoped narrowly in `src-tauri/capabilities/default.json` (currently only `core:default`, `opener:default`). Do not broaden permissions or bypass Tauri capabilities for convenience.

## Engineering standards (project-specific)

- **TypeScript**: `strict`, `noUnusedLocals`, `noUnusedParameters` are on. Use `<script setup lang="ts">` SFCs, Composition API, `ref`/`computed`; keep native calls wrapped and handle rejection/loading/error states in the UI. `vite.config.ts` intentionally lacks `@types/node` (has `@ts-expect-error` on `process` import) — keep that pattern or add the dep deliberately.
- **Rust**: expose narrow `#[tauri::command]` functions with validated arguments, no `unwrap`/panic on user input or file errors; return `Result<T, String>`/typed errors. Keep `main.rs` as thin wrapper around `tauri_pylot_lib::run()`. Remember `tauri-pylot/src-tauri/gen/schemas` is generated.
- **Security**: treat frontend input as untrusted at the command boundary; validate/join paths safely, reject traversal, never log secrets or sensitive paths/data. No secrets in source, docs, or logs.
- **Docs**: every implementation change, bug fix, or requirement/decision change must be documented in the respective requirement specification under `.specs/requirements/` when the change affects it (and in `docs/` when relevant); never leave outdated documentation. Only document verified, implemented behavior. Before reporting completion, search and reconcile stale or contradictory statements across the current ticket spec and all related parent/child/cross-ticket specs (e.g. changed labels, UI behavior, commands, decisions, acceptance criteria, test counts), not just append new notes. Keep Markdown consistent with existing VitePress pages (frontmatter, relative links, sidebar entry in `.vitepress/config.mts` when adding pages).
- **Dependencies**: prefer existing capabilities; do not upgrade frameworks/tooling or add packages without explicit need and user approval. Keep `bun.lock` files intact and use bun (not npm/pnpm). Do not commit secrets or local env files.
- **Performance**: avoid unnecessary rendering/file I/O/background work; premature optimization is not desired, but justify expensive operations.

## Jira-driven workflow

Jira is the source of truth for task scope and acceptance criteria. No Jira integration/MCP tool is configured in this workspace — if an issue is not provided in the prompt, ask for the issue key/description or work from the explicit request. Never invent issue keys, requirements, or acceptance criteria, and never claim a Jira status/comment was updated unless actually performed.

1. **Understand**: identify Jira key, scope, acceptance criteria, affected project (docs vs. Tauri vs. both), relevant files, constraints.
2. **Plan**: concise approach, files to touch, validation plan for each acceptance criterion, regression risks.
3. **Implement**: focused changes only within scope; no unrelated refactors; preserve existing behavior; add tests when tooling exists or is approved.
4. **Verify**: run the commands above (docs build for docs changes; `bun run build` and/or `cargo check`/`cargo test` for app changes). A successful docs/TS build is the minimum evidence. Reconcile affected `.specs/requirements/` specs and docs so no outdated statements remain. Inspect `git diff` (and `git -C tauri-pylot status` for app changes).
5. **Report**: Jira key, summary, affected files, acceptance-criteria verification, commands run + results, documentation updated, limitations, follow-up risks. Never claim success without executed evidence; report skipped/unavailable checks explicitly.

**Definition of done**: acceptance criteria verified, correct project touched, architecture/JSON integrity preserved, no tests weakened/removed, respective requirement specs/docs updated with no outdated statements, diffs reviewed, limitations reported.

## Frontend Guidelines

- Use Vue 3 with Composition API.
- Use Tailwind CSS for styling and layout.
- Avoid inline styles.
- Prefer reusable components over duplicated markup.
- Follow the visual specifications defined in `design.md`.
- Do not introduce additional CSS frameworks.

## Design Guidelines

- Before implementing or modifying any UI component, read and follow the specifications defined in `design.md`.
- Maintain visual consistency across all application screens.
- Do not introduce new colors, typography, spacing values or component styles without a valid reason.
- If a design decision is not covered by `design.md`, follow the existing design patterns before introducing a new one.
- If a new design decision is necessary, update `design.md` accordingly.

## Restrictions

- Never introduce a database or redesign the Tauri/VitePress separation.
- Never perform destructive data operations (deleting/overwriting JSON data or `tauri-pylot/` files) without explicit authorization; never overwrite user changes.
- Never edit/commit `.vitepress/cache` or `tauri-pylot/src-tauri/gen`, never touch root-tracked `node_modules/` intentionally, never modify ignore rules or nested Git config to force `tauri-pylot/` into root Git.
- Never silently swallow errors or report success for unverified or unexecuted work.
- Never leave requirement specs or documentation outdated after a change: update every affected `.specs/requirements/` file (including related parent/child/cross-ticket specs) to match the final implemented behavior.
- When uncertain, inspect the actual implementation and ask rather than assuming.
