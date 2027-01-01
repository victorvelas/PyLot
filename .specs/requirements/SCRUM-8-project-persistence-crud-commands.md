# SCRUM-8 - Project persistence v2 and CRUD filesystem commands

## Metadata

- **Jira:** [SCRUM-8](https://victorvelaslst-1798727921483.atlassian.net/browse/SCRUM-8)
- **Type:** Historia (Story)
- **Status:** Por hacer
- **Parent:** [SCRUM-7](https://victorvelaslst-1798727921483.atlassian.net/browse/SCRUM-7)
- **Created:** 2026-12-31 (Jira)
- **Last Updated:** 2026-12-31

> Jira sync note: Created in Jira as Historia (Story) SCRUM-8 (status: Por hacer), assigned to Victor Velasquez, label `App`, priority Medium, sprint SCRUM Sprint 0.

## 1. Requirement

Implement Rust/backend persistence and Tauri commands for project create/read/update/delete, thumbnail import, and managed folder/README creation.

## 2. Context

Current `projects.json` v1 read-only model/commands. No DB allowed. Rust owns file access/validation.

## 3. Functional Requirements

1. Backward-compatible read of v1 and v2 `projects.json`.
2. `get_project(project_id)` returns project or clear not-found error.
3. `create_project(input)` validates, enforces uniqueness, creates managed project folder `{PyLotProjectsPath}/projects/{alias}`, creates `README.md` only if missing (type-specific, <=4 lines), imports thumbnail when provided, saves v2 record atomically, returns project.
4. `update_project(project_id, input)` validates, enforces uniqueness excluding self, updates mutable fields, keeps project type immutable, does not rename/move folder on alias change, updates `updated_at`.
5. `delete_project(project_id)` removes JSON record then attempts folder delete; missing folder => success; folder delete failure after record removal => success-with-warning.
6. `import_project_thumbnail`/equivalent validates and stores thumbnail (`png/jpg/jpeg/gif`, max 100 MB) in managed thumbnail dir.
7. Expose `check_git_available` for UI.

## 4. Business Rules and Decisions

- Q3=A v2 compat; Q4=A id immutable; Q5=A folder path; Q6/G6=D thumbnail rules; Q7=A types; Q12=A delete semantics; Q13/G5=D case-sensitive uniqueness + validation.
- Create fails if target folder exists.
- Name/alias required, trimmed, case-sensitive unique. Alias kebab-case. Description max 500. Git repo URL required when use_git true.
- Thumbnail replacement removes old managed thumbnail only if inside managed thumbnail dir.
- No destructive rollback of saved local record/folder on git failure (handled by git flow).

## 5. Technical Approach

- Extend `models/project.rs` with `ProjectType`, v2 fields/defaults, input/result DTOs.
- Add atomic JSON write helper in utilities.
- Extend `services/projects_service.rs` for normalize/validate/CRUD/thumbnail/README.
- Extend commands/lib registration.

## 6. Proposed Implementation

```rust
pub struct DeleteProjectResult { pub deleted_record: bool, pub deleted_folder: bool, pub warning: Option<String> }
```
README content selected by `ProjectType`, <= 4 lines, created only if missing.

## 7. Implementation Checklist

- [ ] v2 model + defaults.
- [ ] atomic write.
- [ ] path helpers.
- [ ] CRUD + thumbnail commands/services.
- [ ] uniqueness/validation.
- [ ] README create-if-missing.
- [ ] delete warning behavior.
- [ ] Rust tests (v1 compat, validation, uniqueness, thumbnail rules, delete behavior).

## 8. Definition of Done

- Commands registered and compile.
- v1 data loads; CRUD/validation works.
- `cargo check`/`cargo test` pass.

## 9. Dependencies and Related Issues

- Parent: SCRUM-7. Blocks SCRUM-9 and SCRUM-10.

## 10. Additional Considerations

- Constrain deletes/paths to managed storage root.
- Large thumbnail copy (100 MB) needs clear errors.
