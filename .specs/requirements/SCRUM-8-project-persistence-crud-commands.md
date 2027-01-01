# SCRUM-8 - Project persistence v2 and CRUD filesystem commands

## Metadata

- **Jira:** [SCRUM-8](https://victorvelaslst-1798727921483.atlassian.net/browse/SCRUM-8)
- **Type:** Historia (Story)
- **Status:** En curso
- **Parent:** [SCRUM-7](https://victorvelaslst-1798727921483.atlassian.net/browse/SCRUM-7)
- **Created:** 2026-12-31 (Jira)
- **Last Updated:** 2027-01-01

> Jira sync note: SCRUM-8 transitioned from Por hacer to En curso on 2027-01-01. Implementation completed locally; awaiting user acceptance (not moved to Finalizado). Branch: `feat/SCRUM-8-project-persistence-crud-commands`.

## 1. Requirement

Implement Rust/backend persistence and Tauri commands for project create/read/update/delete, thumbnail import, and managed folder/README creation.

## 2. Context

- Affected project: `tauri-pylot/` (nested repo), Rust backend in `src-tauri/`.
- Baseline: `projects.json` v1 read-only model/commands (`list_projects`, `get_project_thumbnail`). No DB allowed. Rust owns file access/validation.
- Storage root: `{app_data_dir}/PyLotProjects` (`storage_root` in `utilities/json_utilities.rs`), projects file `projects.json`, managed project folders `{storage_root}/projects/{alias}`, managed thumbnails `{storage_root}/projects/thumbnail/`.

## 3. Functional Requirements

1. Backward-compatible read of v1 and v2 `projects.json`.
2. `get_project(project_id)` returns project or clear not-found error.
3. `create_project(input)` validates, enforces uniqueness, creates managed project folder `{PyLotProjectsPath}/projects/{alias}`, creates `README.md` only if missing (type-specific, <=4 lines), imports thumbnail when provided, saves v2 record atomically, returns project.
4. `update_project(project_id, input)` validates, enforces uniqueness excluding self, updates mutable fields, keeps project type immutable, does not rename/move folder on alias change, updates `updated_at`. SCRUM-9 edit UI keeps alias fixed after creation. `open_project_folder(project_id)` validates the project and managed-folder boundary then opens the project directory.
5. `delete_project(project_id)` removes JSON record then attempts folder delete; missing folder => success; folder delete failure after record removal => success-with-warning.
6. `import_project_thumbnail`/equivalent validates and stores thumbnail (`png/jpg/jpeg/gif`, max 100 MB) in managed thumbnail dir.
7. Expose `check_git_available` for UI.

## 4. Business Rules and Decisions

- Q3=A v2 compat; Q4=A id immutable; Q5=A folder path; Q6/G6=D thumbnail rules; Q7=A types; Q12=A delete semantics; Q13/G5=D case-sensitive uniqueness + validation.
- Create fails if target folder exists.
- Name/alias required, trimmed, case-sensitive unique. Alias kebab-case. Description max 500. Git repo URL required when `use_git` true.
- Thumbnail replacement removes old managed thumbnail only if inside managed thumbnail dir.
- No destructive rollback of a saved local record/folder on git failure (handled by git flow in SCRUM-10).
- **Approved during implementation (2027-01-01):**
  - Add direct `uuid = { version = "1", features = ["v4"] }` dependency (already present transitively in `Cargo.lock`) for UUID project ids and UUID thumbnail filenames (Q4/Q6).
  - Thumbnail contract: `create_project`/`update_project` accept `thumbnailSourcePath` and import via shared Rust helper; `import_project_thumbnail(sourcePath)` command is also exposed and returns the managed relative filename.
- Implementation decisions (no functional conflict):
  - `alias = "thumbnail"` is rejected as reserved because `{projects_root}/thumbnail` is the managed thumbnail directory; delete also refuses to remove any direct child named `thumbnail`.
  - Managing folder deletion requires the stored `project_dir` to resolve to a direct child of `{projects_root}`; symlinks and paths outside the managed root are rejected and surfaced via the delete warning.
  - When `use_git` is false, `git_repository_url` is cleared and `git_push_on_save` is set false.
  - `project_type` is omitted from `UpdateProjectInput` and remains immutable; unknown fields sent by clients are ignored.
  - `project_dir` is stored as an absolute path string; `thumbnail` is stored as a relative filename inside the managed thumbnail directory.
  - Legacy v1 records without `alias` derive a kebab-case alias from `name` on load; missing v2 fields default to `project_type=other`, `project_dir=null`, `use_git=false`, `git_repository_url=null`, `git_push_on_save=false`.
  - Validation errors returned as strings prefixed with the field key (e.g. `name: ...`, `alias: ...`, `description: ...`, `git_repository_url: ...`, `thumbnail: ...`) to support field mapping in the UI.
  - Atomic JSON writes use a temp file in the destination directory, `flush`/`sync_all`, then rename; a process-wide `Mutex` serializes project write operations.
  - UTC timestamps are generated in ISO-8601 `YYYY-MM-DDTHH:MM:SSZ` format with a std-only helper (no date crate added).

## 5. Technical Approach

- Extended `models/project.rs` with `ProjectType`, v2 `Project` fields/defaults, `CreateProjectInput`/`UpdateProjectInput` (camelCase serde), `DeleteProjectResult`, constants.
- Added `models/git.rs` with `GitAvailability`.
- Added atomic write helper and `projects_root` in `utilities/json_utilities.rs`; added `utilities/time_utilities.rs`.
- Extended `services/projects_service.rs` with v1/v2 loading, normalization/validation, CRUD, thumbnail import/replacement/removal, README helpers, path safety checks.
- Added `services/git_service.rs` with `check_git_available` (`git --version`).
- Extended `commands/projects_commands.rs` and registered commands in `lib.rs` (including `open_project_folder` for SCRUM-9 reveal, backed by `resolve_managed_project_dir` + `tauri_plugin_opener::open_path`).

### Command contracts

- `get_project(project_id: string) -> Project`
- `create_project(input: CreateProjectInput) -> Project` where input fields (camelCase): `name`, `alias`, `description`, `projectType`, `useGit`, `gitRepositoryUrl`, `gitPushOnSave`, `thumbnailSourcePath`.
- `update_project(project_id: string, input: UpdateProjectInput) -> Project` where input fields (camelCase): `name`, `alias`, `description`, `useGit`, `gitRepositoryUrl`, `gitPushOnSave`, `thumbnailSourcePath` (no `projectType`).
- `delete_project(project_id: string) -> DeleteProjectResult { deleted_record, deleted_folder, warning }`
- `open_project_folder(project_id: string) -> ()` (validates project + managed project folder boundary, then opens directory; added for SCRUM-9 reveal actions)
- `import_project_thumbnail(source_path: string) -> string` (managed relative filename)
- `check_git_available() -> GitAvailability { installed, version }`
- Existing `list_projects` and `get_project_thumbnail` unchanged.

## 6. Proposed Implementation

```rust
pub struct DeleteProjectResult { pub deleted_record: bool, pub deleted_folder: bool, pub warning: Option<String> }
```
README content selected by `ProjectType`, <= 4 lines, created only if missing.

## 7. Implementation Checklist

- [x] v2 model + defaults.
- [x] Atomic write.
- [x] Path helpers.
- [x] CRUD + thumbnail commands/services.
- [x] Uniqueness/validation.
- [x] README create-if-missing.
- [x] Delete warning behavior.
- [x] Rust tests (v1 compat, validation, uniqueness, thumbnail rules, delete behavior).

## 8. Definition of Done

- Commands registered and compile.
- v1 data loads; CRUD/validation works.
- `cargo check`/`cargo test` pass.

## 9. Dependencies and Related Issues

- Parent: SCRUM-7. Blocks SCRUM-9 and SCRUM-10.
- SCRUM-10 will add Git bootstrap/push/remove-git on top of the v2 model and `git_service`; `check_git_available` is available now.
- SCRUM-9 will consume the new commands and camelCase input DTOs; frontend typed wrappers/types are intentionally not part of SCRUM-8.

## 10. Additional Considerations

- Constrain deletes/paths to managed storage root.
- Large thumbnail copy (100 MB) needs clear errors.

## 11. Affected Files and Modules

- `tauri-pylot/src-tauri/Cargo.toml` (`uuid` dependency)
- `tauri-pylot/src-tauri/src/models/project.rs`
- `tauri-pylot/src-tauri/src/models/git.rs`
- `tauri-pylot/src-tauri/src/models/mod.rs`
- `tauri-pylot/src-tauri/src/utilities/json_utilities.rs`
- `tauri-pylot/src-tauri/src/utilities/time_utilities.rs`
- `tauri-pylot/src-tauri/src/utilities/mod.rs`
- `tauri-pylot/src-tauri/src/services/projects_service.rs`
- `tauri-pylot/src-tauri/src/services/git_service.rs`
- `tauri-pylot/src-tauri/src/services/mod.rs`
- `tauri-pylot/src-tauri/src/commands/projects_commands.rs`
- `tauri-pylot/src-tauri/src/lib.rs`
- `tauri-pylot/src-tauri/src/tests/projects_tests.rs` (updated v2 version expectation and sample model)
- `tauri-pylot/src-tauri/src/tests/projects_crud_tests.rs` (new)
- `tauri-pylot/src-tauri/src/tests/utilities_tests.rs` (new)
- `tauri-pylot/src-tauri/src/tests/mod.rs`

## 12. Testing Information

Executed on 2027-01-01 from `tauri-pylot/src-tauri` / `tauri-pylot`:

- `cargo test` — 32 passed at original SCRUM-8 completion; latest full suite 43 passed, 0 failed (includes SCRUM-9 preview/open-folder validation tests).
- `cargo check` — passed.
- `bun run build` (`vue-tsc --noEmit && vite build`) — passed.

Manual desktop verification through the Tauri UI is not available until SCRUM-9 wires the frontend commands.
