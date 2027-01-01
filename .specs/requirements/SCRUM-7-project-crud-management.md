# SCRUM-7 - Project CRUD management with local JSON persistence and optional Git bootstrap

## Metadata

- **Jira:** [SCRUM-7](https://victorvelaslst-1798727921483.atlassian.net/browse/SCRUM-7)
- **Type:** Epic
- **Status:** Por hacer
- **Parent:** None
- **Created:** 2026-12-31 (Jira)
- **Last Updated:** 2027-01-01

> Jira sync note: Created in Jira as Epic SCRUM-7 (status: Por hacer), assigned to Victor Velasquez, label `App`, priority Medium. Children: SCRUM-8, SCRUM-9, SCRUM-10.

## 1. Requirement

Add project management (create, update, delete) for PyLot projects. Projects list gets a top-right "New project" button opening `/projects/new`. Create/edit forms capture project metadata, optional thumbnail, and optional Git bootstrap. Data is stored in the local `projects.json` file (no DB). Project folder is created on create.

## 2. Context

- Affected project: `tauri-pylot/` (Tauri 2 + Vue 3 + TS + Vite; separate nested git repo).
- Current baseline: read-only projects list (`/`) backed by `projects.json` v1 (`id,name,description,thumbnail,created_at,updated_at`), commands `list_projects`/`get_project_thumbnail`. No create/update/delete, no project folders, no git integration.
- Constraints: no DB (JSON only), Rust owns file/git access/validation, atomic JSON writes, narrow Tauri capabilities, no `unwrap` on user/file errors, no new deps without approval, follow `design.md`.

## 3. Functional Requirements

1. Create project from `/projects/new` (Basics + Git cards) and persist to JSON + create folder.
2. Update project from `/projects/{projId}/` (reuses form) with project type and alias read-only (alias fixed after creation).
3. Delete project from update page danger zone and list `...` menu; confirm before delete. Card menu also offers Reveal (opens managed folder) and Update (opens edit page); card name/thumbnail are non-interactive.
4. Optional Git bootstrap (init/README/initial commit/remote/push-on-save) and remove-git.
5. Backward-compatible read of existing v1 records.

## 4. Business Rules and Decisions (confirmed)

- Q1=A: Jira issue creation requested; created in Jira as Epic SCRUM-7 with children SCRUM-8, SCRUM-9, and SCRUM-10.
- Q2=A: Epic + child issues.
- Q3=A: v2 schema with backward-compatible read for v1. Missing new fields default safely (`alias` derived from name, `project_type` legacy/other-safe default, git fields false/null/false, `project_dir` null).
- Q4=A: `id` UUID is immutable route/command identifier (`/projects/:projectId`). Alias is unique and fixed after creation (read-only on edit, never re-derived on name change); stored folder path remains authoritative and the folder is never renamed/moved.
- Q5=A: Create folder at `{PyLotProjectsPath}/projects/{alias}`. Store folder path in record. Fail if target exists.
- Q6/G6=D: Thumbnail picker allows `.png/.jpg/.jpeg/.gif`, max 100 MB, copied into `{PyLotProjectsPath}/projects/thumbnail/` with safe unique filename (UUID + extension), store relative path in JSON. Preview before save. Replacing thumbnail removes old managed thumbnail only if inside managed thumbnail dir.
- Q7=A: Project types (stable keys): `web-django` (Web app - Django), `web-flask` (Web app - Flask), `web-fastapi` (Web API - FastAPI), `data-science` (Data science / notebooks), `ml-tensorflow` (ML - TensorFlow), `ml-pytorch` (ML - PyTorch), `automation-script` (Automation / script), `package-library` (Python package/library), `other` (Other). Required single-select, read-only on update.
- Q8=D/G1=A/G2=D: "Pull" wording was wrong; use **Push on save**. On create (Use git enabled): `git init` (if needed) in project folder; create `README.md` only if missing with brief type-specific intro (<= 4 lines); create initial commit `Repository initialization` (`--allow-empty` allowed); `git remote add origin <repoUrl>` (or set-url). If "Push on save" checked: `git push -u origin <current-branch>` after remote config.
- G3=A: On update transitioning no-git -> Use git, run same bootstrap; do not replace README if it exists.
- G4=A: No destructive rollback on git step failure. Persist local record/folder/local git state already created; return clear actionable error stating which step failed (e.g. "Project was saved locally, but initial push failed: ...").
- Q10/G10=A: Rust checks `git --version`. UI disables Use git toggle with helper text when unavailable; re-check on form load; block submit when Use git requested but git unavailable.
- Q11=A: Remove git confirmation deletes only `{projectFolder}/.git`; keeps other files. On success clear git fields in JSON (`use_git=false`, repo URL/push settings cleared) and show enabled/empty Git section. On failure show error and keep state unchanged.
- Q12=A: Delete requires confirmation. Remove JSON record, then attempt folder delete. Missing folder => success. If folder delete fails after record removal, show warning: "The project was removed, but the directory is stuck, make sure there is no any application using that project and try to remove it by yourself". No record rollback.
- Q13/G5=D: Use `@tanstack/vue-form` (new dep, approval required). Required: name, type, repo URL when Use git checked. Alias required, kebab-case, auto-derived and read-only on create (empty name clears alias); fixed on edit. Name and alias unique **case-sensitive** (trimmed). Description max 500. Red border + inline error label near each invalid field; Rust revalidates and returns field-mappable errors.
- Q14=A: `...` actions button on each ProjectCard (grid/list) with menu containing Reveal, Update, and Delete (not clipped by card overflow); card name/thumbnail are non-interactive. Reuse same confirm dialog/component and success/warning notification pattern. Update page has bottom danger-zone delete button; create page does not. Edit header has "Reveal in file explorer"; all routes share `AppLayout` dimensions, header, and footer.

## 5. Technical Approach

- Rust: v2 models/serde defaults, CRUD commands, atomic JSON writes, managed path validation, thumbnail import, git service via `std::process::Command` (arg arrays, no shell).
- Vue: routes `/projects/new` and `/projects/:projectId`, reusable ProjectForm/delete dialog/actions menu, typed invoke wrappers, tanstack-form validation.
- Tauri capabilities: review narrowly; current default is `core:default` + `opener:default` only.

## 6. Proposed Implementation

- Commands: `get_project`, `create_project`, `update_project`, `delete_project`, `import_project_thumbnail`, `check_git_available`, `remove_project_git`, `open_project_folder` (plus existing list/thumbnail).
- Data: Project v2 adds `alias`, `project_type`, `project_dir`, `use_git`, `git_repository_url`, `git_push_on_save`.
- README templates by type, <= 4 lines, created only if missing.

## 7. Implementation Checklist

- [ ] Child 1: Project persistence v2 and CRUD filesystem commands (SCRUM-8).
- [ ] Child 2: Project create/edit UI, validation, and delete actions (SCRUM-9).
- [ ] Child 3: Optional Git bootstrap, push-on-save, and remove-git flow (SCRUM-10).
- [ ] Dep approvals (`@tanstack/vue-form`; any capability/dialog addition).
- [ ] Manual desktop verification.

## 8. Definition of Done

- All child acceptance criteria met.
- No DB; JSON only; v1 records load/edit safely.
- `cargo check`/`cargo test` and `bun run build` pass for touched project.

## 9. Dependencies and Related Issues

- Related baseline: SCRUM-6 (read-only project list).
- Child issues: SCRUM-8 (blocks SCRUM-9 and SCRUM-10), SCRUM-10 (blocks SCRUM-9).
- Future: per-type project scaffolding/config; storage dir settings.

## 10. Additional Considerations

- Git auth/network failures are expected; must be actionable/non-destructive.
- Folder deletion is destructive; constrain to managed project path.
- 100 MB thumbnail max requires UI+Rust validation.
