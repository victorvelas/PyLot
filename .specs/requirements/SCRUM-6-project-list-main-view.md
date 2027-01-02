# Project list main view with grid/list toggle, search, sorting, and pagination

## Metadata

- **Jira:** SCRUM-6
- **Type:** Historia (Story)
- **Status:** En curso
- **Parent:** None
- **Created:** 2026-12-31T16:05:40.785-05:00
- **Last Updated:** 2026-12-31 (local implementation pass; Jira not updated)

## 1. Requirement

Original user request:

> I need the main app view with the full list of projects managed by pylot (remember, the persistency system should be handled by a json file), so this projects recorded on the json file will be listed on this main view, the page should handle the views as grid or rows using a toggle button who will change that filter using the querystring, also, I need a pagination configurable (25 as default, 50, and 100), each item of the list should show next data: project name, project description, thumbnail. Also, I need an Input:search (use a debounced search with 200 ms to avoid overcalls) to filter rows by Project name
>
> Out of scope: The form to create new projects will be delegated for a future ticket

Expected application behavior: the main view lists the projects stored in a JSON file with item name, description, and thumbnail; supports grid/list layout toggle, 200 ms debounced name search, sort criteria and direction, configurable pagination (25 default, 50, 100), and keeps all list/filter state in the query string. The create-project form and app settings view are out of scope.

## 2. Context

- `tauri-pylot/` is still the near-default Tauri 2 + Vue 3 + TypeScript + Vite template. `src/App.vue` only contains the sample `greet` demo; `src-tauri/src/lib.rs` only exposes `greet`.
- No JSON persistence or filesystem access is implemented yet.
- No router is installed.
- Architecture constraints from `AGENTS.md`: no database, JSON persistence only, file access in Rust commands with typed serde models, validation and meaningful errors, no `unwrap`/panic on user input or file errors, dependencies only with approval, `design.md` must drive UI styling.
- Jira project `SCRUM` (PyLot -proj) supports `Epic`, `Historia`, `Tarea`, `Subtask`. `SCRUM-5` (architecture definition) is completed.

## 3. Functional Requirements

1. The main view (`/`) renders the list of projects managed by PyLot.
2. Projects are read from a JSON file; the frontend never accesses the filesystem directly â€” it calls Rust `#[tauri::command]` commands.
3. Each project item displays: project name, project description, and thumbnail.
4. When a project has no thumbnail (or the thumbnail file is missing/invalid), a bundled generic placeholder thumbnail is rendered.
5. A toggle button switches the layout between grid and rows; the selected mode is reflected in the query string as `view=grid|list` (default `grid`).
6. A search input filters projects by project name using a 200 ms debounce; the trimmed search text is stored in `q`.
7. A sort criteria select offers `newest` (`created_at`), `recently_updated` (`updated_at`), and `name` (case-insensitive), stored in `sort`.
8. A sort direction control offers `asc` and `desc`, stored in `order`.
9. A page size selector offers 25 (default), 50, and 100, stored in `pageSize`.
10. Pagination is available with previous/next controls and current page/total information; the current 1-based page is stored in `page`.
11. Changing `q`, `pageSize`, `sort`, or `order` resets `page` to 1.
12. The query string is validated/normalized on load; invalid or missing values fall back to defaults:
    - `view=grid`, `q=""`, `page=1`, `pageSize=25`, `sort=newest`, `order=desc`.
13. Loading indicator is shown while fetching; distinct empty states exist for â€œno projects yetâ€ and â€œno projects match the searchâ€; JSON/command failures show an explicit error state with a Retry action.
14. There is no create-project action/button in this ticket.

## 4. Business Rules and Decisions

- **Persistence:** JSON only, no database. Rust owns all file reads/writes/serialization. Persistent document is versioned: `{ "version": 1, "projects": [...] }`.
- **Hardcoded root:** `PyLotProjectsPath` = Tauri `app_data_dir()/pylot-projects` (e.g. `%APPDATA%\com.victorvelas.tauri\pylot-projects`). JSON file at `{PyLotProjectsPath}/projects.json`; thumbnails at `{PyLotProjectsPath}/projects/thumbnail/<file>`. Future settings view will override this root.
- **Project record:** `id` (UUID string), `name` (string), `description` (string), `thumbnail` (optional relative path under `projects/thumbnail`), `created_at` (UTC), `updated_at` (UTC). Timestamps use UTC ISO 8601 `YYYY-MM-DDTHH:mm:ssZ`; `updated_at` is initialized equal to `created_at`.
- **Read-only scope:** Missing `projects.json` returns an empty list without creating or overwriting any file. Malformed JSON, invalid structure, or unsupported `version` returns a meaningful error. Write/save commands are deferred to the future create/edit project ticket.
- **Thumbnail validation:** Only `.png`, `.jpg`, `.jpeg`, `.gif` (case-insensitive) under `{PyLotProjectsPath}/projects/thumbnail` are allowed. Paths are resolved and canonicalized; traversal, absolute paths, and paths escaping the thumbnail root are rejected.
- **Thumbnail delivery:** Rust returns a `data:image/...;base64,...` data URL (using the approved `base64` crate); absent/missing file returns no thumbnail and the UI shows the generic placeholder.
- **Search:** trimmed, case-insensitive substring match on `name`.
- **Sorting:** `newest` â†’ `created_at`, `recently_updated` â†’ `updated_at`, `name` â†’ case-insensitive `name`; direction `asc|desc`; default `newest` + `desc`.
- **Pagination:** default `pageSize=25`; allowed `25|50|100`; 1-based page. Filtering/sorting/pagination are executed in Rust.
- **Query string:** all list state (`view`, `q`, `page`, `pageSize`, `sort`, `order`) is kept in the URL query via `vue-router` (`createWebHistory`) using `router.replace`; search updates `q` after the 200 ms debounce.
- **Framework decisions:** `vue-router` added for routing/query state; `base64` crate added for thumbnail data URLs. No other new dependencies.
- **Clarification decisions:** single `Historia` in `SCRUM`; assigned to Victor Velasquez, added to active sprint (`SCRUM Sprint 0`), label `App`, priority Medium; Rust unit tests with `cargo test`; read-only persistence in this ticket.

## 5. Technical Approach

### Rust backend (`tauri-pylot/src-tauri`)

- Add a `projects` module containing the `Project` serde model, versioned document parsing, filtering/sorting/pagination, thumbnail path validation/encoding, and the Tauri commands.
- Resolve the storage root from `AppHandle::path().app_data_dir()` + `pylot-projects`.
- Expose and register:
  - `list_projects(query, page, page_size, sort, order) -> Result<ProjectListPage, String>`
  - `get_project_thumbnail(thumbnail) -> Result<Option<String>, String>`
- Keep `main.rs` as a thin wrapper; register new commands in `lib.rs`'s `tauri::generate_handler!`.
- Add `base64` to `Cargo.toml` (approved). Use typed errors (`Result<T, String>`) with clear messages; no `unwrap`/panic on file/user input.

### Vue frontend (`tauri-pylot/src`)

- Install `vue-router`, create `src/router/index.ts` with `createWebHistory()` and route `/` â†’ `ProjectsView`; mount router in `src/main.ts` and render `<RouterView />` (now wrapped by the shared `AppShell` left-sidebar shell introduced in `SCRUM-11`; the main view heading is "My projects").
- `src/types/projects.ts`: `Project`, `ProjectListParams`, `ProjectListPage`, `ViewMode`, `SortField`, `SortOrder`, `ProjectListQuery` types.
- `src/services/projects.ts`: typed wrappers around `invoke("list_projects", ...)` and `invoke("get_project_thumbnail", ...)`, propagating errors.
- `src/composables/useProjectListQuery.ts`: parse/normalize `route.query` with defaults; update via `router.replace`; sync reactive state from route.
- `src/views/ProjectsView.vue`: orchestrates query state, fetching on query change, loading/error/empty states, debounced search input.
- Components under `src/components/projects/`: toolbar (search, grid/list toggle, sort select, direction control, page size select), grid/list renderers, pagination, project item, and thumbnail with generic placeholder.
- Style with Tailwind utilities using `design.md` tokens; extend `src/assets/css/main.css` theme variables from the documented palette (no arbitrary colors/typography). No inline styles. Accessible controls with labels, `aria-pressed`/selected states, keyboard focus, `aria-live` for loading/error where appropriate.
- Use inline SVG icons consistent with the documented icon style rather than adding an icon dependency.

## 6. Proposed Implementation

> All code in this section is a **proposal** (not existing implementation). Verified existing files: `tauri-pylot/src/App.vue`, `tauri-pylot/src/main.ts`, `tauri-pylot/src-tauri/src/lib.rs`, `tauri-pylot/src-tauri/src/main.rs`, `tauri-pylot/src-tauri/Cargo.toml`, `tauri-pylot/package.json`.

### JSON document (`{PyLotProjectsPath}/projects.json`)

```json
{
  "version": 1,
  "projects": [
    {
      "id": "b1f4c2a0-7a8f-4d2e-9e21-4c5a9f0d3a11",
      "name": "Pylot",
      "description": "Desktop application for managing projects",
      "thumbnail": "pylot.png",
      "created_at": "2026-12-31T14:00:00Z",
      "updated_at": "2026-12-31T14:00:00Z"
    }
  ]
}
```

### Rust model and command contracts (proposed)

```rust
#[derive(Debug, Clone, Serialize, Deserialize)]
pub struct Project {
    pub id: String,
    pub name: String,
    pub description: String,
    #[serde(default)]
    pub thumbnail: Option<String>,
    pub created_at: String,
    pub updated_at: String,
}

#[derive(Debug, Deserialize)]
#[serde(rename_all = "snake_case")]
pub enum SortField {
    Newest,
    RecentlyUpdated,
    Name,
}

#[derive(Debug, Deserialize)]
#[serde(rename_all = "lowercase")]
pub enum SortOrder {
    Asc,
    Desc,
}

#[derive(Debug, Serialize)]
pub struct ProjectListPage {
    pub items: Vec<Project>,
    pub total: usize,
    pub page: usize,
    pub page_size: usize,
}

#[tauri::command]
pub fn list_projects(
    app: tauri::AppHandle,
    query: Option<String>,
    page: usize,
    page_size: usize,
    sort: SortField,
    order: SortOrder,
) -> Result<ProjectListPage, String>;

#[tauri::command]
pub fn get_project_thumbnail(
    app: tauri::AppHandle,
    thumbnail: String,
) -> Result<Option<String>, String>;
```

Storage helpers read `app_data_dir()/pylot-projects/projects.json`, return an empty vector when the file is absent, validate `version == 1`, filter by trimmed lowercase `name.contains(...)`, sort with deterministic tie-breaker, and slice the requested page. Thumbnail helper validates relative path components and allowed extension, canonicalizes against `{root}/projects/thumbnail`, maps extension to MIME, and encodes bytes as `data:{mime};base64,{data}` with `base64::engine::general_purpose::STANDARD`.

### Frontend query model (proposed)

```ts
export type ViewMode = "grid" | "list";
export type SortField = "newest" | "recently_updated" | "name";
export type SortOrder = "asc" | "desc";
export type PageSize = 25 | 50 | 100;

export interface ProjectListQuery {
  view: ViewMode;
  q: string;
  page: number;
  pageSize: PageSize;
  sort: SortField;
  order: SortOrder;
}

export const DEFAULT_QUERY: ProjectListQuery = {
  view: "grid",
  q: "",
  page: 1,
  pageSize: 25,
  sort: "newest",
  order: "desc",
};

export async function listProjects(params: ProjectListQuery) {
  return invoke<ProjectListPage>("list_projects", {
    query: params.q,
    page: params.page,
    pageSize: params.pageSize,
    sort: params.sort,
    order: params.order,
  });
}
```

Parsing normalizes `route.query` values (invalid values â†’ defaults, `page` positive integer), and mutations call `router.replace({ query: normalized })`. The view watches `route.query`, fetches projects, and refreshes when params change. Search input keeps local state and commits trimmed `q` after 200 ms while resetting `page` to 1. If the requested page exceeds available pages, clamp to the last valid page (or page 1 with no projects) and synchronize the query string with the returned `page`. Thumbnail retrieval failures for an item fall back to the generic placeholder without failing the page.

## 7. Implementation Checklist

> Implementation note (2026-12-31): Implemented in 	auri-pylot (Rust commands + Vue router/query UI). Jira MCP was not available in this environment, so SCRUM-6 was not transitioned in Jira; local status remains Por hacer pending Jira sync/acceptance.

- [x] Add `base64` crate to `tauri-pylot/src-tauri/Cargo.toml` and `vue-router` to `tauri-pylot/package.json` (approved dependencies; lock files updated).
- [x] Implement Rust `projects` module: `Project`, versioned JSON document loader, storage root resolution (`app_data_dir()/pylot-projects`), search filter, sorting, pagination, and error handling.
- [x] Implement and register `list_projects` Rust command with validated arguments and typed response.
- [x] Implement and register `get_project_thumbnail` Rust command with path traversal protection, allowed extension checks, MIME mapping, missing-file handling, and base64 data URL encoding.
- [x] Add Rust unit tests (`cargo test`) for JSON parsing/version rejection, missing file behavior, name filtering, sorting by `created_at`/`updated_at`/`name` with directions, pagination math, and thumbnail path/extension/traversal validation.
- [x] Install and configure `vue-router` with `createWebHistory()` and route `/` â†’ `ProjectsView`; update `main.ts` and `App.vue` (now `App.vue` renders `AppShell` around `<RouterView />` and the main view heading is "My projects" per `SCRUM-11`).
- [x] Define frontend TypeScript types and typed `invoke` service wrappers for projects and thumbnails.
- [x] Implement query-string composable parsing/normalizing `view`, `q`, `page`, `pageSize`, `sort`, `order` with defaults and `router.replace` updates.
- [x] Build the main projects view with loading, error + Retry, empty-library, and empty-search states.
- [x] Build toolbar: 200 ms debounced search input, grid/list toggle, sort criteria select, ASC/DESC control, and page size selector (25/50/100).
- [x] Build grid and row project renderers showing thumbnail, name, and description with reusable project item/thumbnail components and generic thumbnail placeholder.
- [x] Build pagination controls with previous/next, current page/total pages, total item count, and correct disabled states.
- [x] Apply `design.md` color/spacing/typography tokens via Tailwind and `main.css`; ensure responsive layout, keyboard accessibility, visible focus, and no inline styles.
- [~] Verify `bun run build`, `cargo check`, and `cargo test` pass; manually verify all query/filter/pagination states and placeholder/error states. Automated checks passed; manual desktop/UI verification not run in this environment.

## 8. Definition of Done

- All functional requirements 1â€“14 are implemented and verified.
- Main view lists projects from `{PyLotProjectsPath}/projects.json` through Rust commands; missing file yields empty library without creating/modifying files; malformed JSON yields a clear error.
- Each item shows name, description, and thumbnail or generic placeholder; thumbnails only load allowed image types from the thumbnail directory.
- Grid/list toggle updates `view` in the query string and layout changes accordingly; default is grid.
- Search filters by name with 200 ms debounce, updates `q`, and resets page to 1; empty/whitespace search shows all projects.
- Sorting by newest, recently updated, and project name works in ASC/DESC and is reflected in `sort` and `order`.
- Pagination supports 25/50/100 page sizes with 25 default, updates `page`/`pageSize`, and resets page on filter/sort/page-size changes.
- Query string is the source of truth for all list state: refreshing/opening a URL with valid params restores view, search, page, page size, sort order; invalid params fall back to defaults.
- Loading, empty library, empty search, thumbnail fallback, and JSON/command error + Retry states behave as specified.
- No create-project UI is added (out of scope).
- `bun run build`, `cargo check`, and `cargo test` pass with the new Rust unit tests.
- No new dependencies beyond `vue-router` and `base64`; no database; `design.md` styling guidelines respected.

## 9. Dependencies and Related Issues

- **Related issues:** `SCRUM-5` (architecture definition; completed). `SCRUM-11` (responsive left sidebar navigation) adds the global app shell around routed views and renames the main view heading to "My projects"; see `.specs/requirements/SCRUM-11-responsive-left-sidebar-navigation.md`.
- **Future tickets:** project creation form, app settings view (`PyLotProjectsPath` configuration), project edit/delete.
- **Dependencies approved:** `vue-router` (frontend) and `base64` (Rust) only. Keep `bun.lock`/`Cargo.lock` updated. No icon or test framework addition.

## 10. Additional Considerations

- Write/atomic-save behavior is intentionally deferred; this ticket must not create or overwrite `projects.json`.
- GIF/PNG/JPEG thumbnails are base64-encoded over IPC; acceptable for thumbnail sizes, but large files may affect performance (revisit if needed in future).
- `createWebHistory()` relies on the app being mounted at `/`; only query params change in this ticket.
- Thumbnail paths must be validated in Rust regardless of frontend input (untrusted boundary).
- The default template `greet` UI in `App.vue` is replaced by the projects main view; since `SCRUM-11`, `App.vue` renders `AppShell` (persistent left sidebar + right scrolling content column) around `<RouterView />`, and the main view heading is "My projects". App behavior changes should be checked against `docs/` per `AGENTS.md`.

