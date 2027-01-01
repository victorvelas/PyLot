# SCRUM-10 - Optional Git bootstrap, push-on-save, and remove-git flow

## Metadata

- **Jira:** [SCRUM-10](https://victorvelaslst-1798727921483.atlassian.net/browse/SCRUM-10)
- **Type:** Historia (Story)
- **Status:** En curso
- **Parent:** [SCRUM-7](https://victorvelaslst-1798727921483.atlassian.net/browse/SCRUM-7)
- **Created:** 2026-12-31 (Jira)
- **Last Updated:** 2027-01-01

> Jira sync note: Created in Jira as Historia (Story) SCRUM-10 (status: Por hacer), assigned to Victor Velasquez, label `App`, priority Medium, sprint SCRUM Sprint 0. Transitioned to En curso on 2027-01-01 and implemented first by explicit user approval so SCRUM-9 can build its UI on the real git backend. Branch: `feat/SCRUM-10-git-bootstrap-push-remove`.

## 1. Requirement

Support optional Git bootstrap for a project folder when "Use git" is enabled. Detect git availability, initialize repo, create README if missing, create initial commit, configure remote, optionally push on save, and allow safe removal of `.git`.

## 2. Context

Current app has no git integration. User clarified original "pull" wording was a mistake: intended action is **push**.

## 3. Functional Requirements

1. Backend reports git availability (`git --version`).
2. Create with Use git enabled runs git bootstrap in project folder.
3. Bootstrap creates `README.md` only if missing (type-specific intro, <= 4 lines) before initial commit.
4. Bootstrap runs `git init` if needed, creates initial commit `Repository initialization` (`--allow-empty` allowed), adds/sets `origin` remote URL.
5. If "Push on save" checked, runs `git push -u origin <current-branch>` after remote config.
6. Update transitioning no-git -> Use git runs same bootstrap; does not replace README.
7. If `.git` exists, UI shows disabled git state and Remove git action.
8. Remove git deletes only `{projectFolder}/.git` after confirmation and clears git metadata in JSON.
9. Git failures return actionable errors and do not roll back already-persisted local project record/folder.

## 4. Business Rules and Decisions

- G1=A: label "Push on save".
- G2=D: on create add README.md only if missing (type-specific, <=4 lines).
- G3=A: on update no-git->Use git run same bootstrap; do not replace README.
- G4=A: no destructive rollback on git failure; persist local record/folder/local git state; return clear actionable step-specific error.
- Q10/G10=A: detect git via `git --version`; UI disables Use git with helper text when unavailable; recheck on form load; block submit when unavailable but requested.
- Q11=A: Remove git deletes only `.git`; success clears git fields in JSON; failure keeps state unchanged.
- Repo URL required when Use git checked.
- **Approved during implementation (2027-01-01):**
  - Implement SCRUM-10 backend before SCRUM-9 (user selected this option to resolve the missing git backend dependency).
  - Add `get_project_git_status(project_id) -> ProjectGitStatus { git_initialized }` so the UI can detect `.git` presence on load (needed by SCRUM-9 requirement 9).
  - `remove_project_git(project_id) -> Project` removes `.git` and returns the updated project with git fields cleared; failure to remove restores the previous JSON record.
  - `check_project_git`/availability is validated in Rust before create/update persists data when `use_git` is requested, returning `Git is not installed or not available in PATH.`; git step failures after persistence return `Project was saved locally, but <step> failed: ...`.
  - Update triggers bootstrap only when `use_git` is true and `.git` is absent in the managed project folder; records without a managed project folder fail with `git initialization failed: ...` before saving.
  - `update_project` service signature now takes `projects_root` to validate the managed project folder before git operations.

## 5. Technical Approach

- Rust `services/git_service.rs` (or equivalent) using `std::process::Command` with arg arrays; current_dir=project folder; capture stdout/stderr; no shell interpolation.
- Bootstrap sequence (proposed):
  1. verify managed project folder exists.
  2. verify git available.
  3. `git init` if `.git` missing.
  4. create README.md only if missing.
  5. `git add README.md`.
  6. if no HEAD commit, `git commit --allow-empty -m "Repository initialization"`.
  7. add/set `origin` remote.
  8. if push_on_save: resolve branch (`git rev-parse --abbrev-ref HEAD`) then `git push -u origin <branch>`.
- Retry/update must be idempotent-ish (avoid duplicate init/commit/remote errors where safe).
- Remove git validates `.git` path is inside managed project folder before `remove_dir_all`.

## 6. Proposed Implementation

```rust
pub struct GitAvailability { pub installed: bool, pub version: Option<String> }
pub fn check_git_available() -> Result<GitAvailability, String>;
pub fn bootstrap_project_git(project_dir: &Path, repository_url: &str, push_on_save: bool, readme_content: &str) -> Result<(), String>;
pub fn remove_project_git_dir(project_dir: &Path) -> Result<(), String>;
```

Error examples:
- "Git is not installed or not available in PATH."
- "Project was saved locally, but git remote configuration failed: ..."
- "Project was saved locally, but initial push failed: ..."

## 7. Implementation Checklist

- [x] Rust git service + safe command runner.
- [x] `check_git_available` command.
- [x] Maintained `check_git_available` from SCRUM-8 and added `bootstrap_project_git`, `remove_project_git_dir`, `has_git_metadata` helpers.
- [x] Integrate bootstrap into create flow.
- [x] Integrate bootstrap into update no-git->git flow.
- [x] README create-if-missing (type-specific <=4 lines).
- [x] Push-on-save.
- [x] Remove-git command/service (only `.git`).
- [x] Actionable error mapping (G4).
- [x] `get_project_git_status` command for UI `.git` detection.
- [x] Rust tests for helpers/path validation, bootstrap, push-on-save (local bare remote, skipped when git unavailable), transition, remove-git, idempotency.

### Command contracts

- `create_project(input) -> Project` — unchanged shape; now bootstraps git after saving when `useGit` is true.
- `update_project(project_id, input) -> Project` — unchanged shape; runs git bootstrap when `input.useGit` is true and `.git` is missing in the managed project folder.
- `check_git_available() -> GitAvailability { installed, version }`.
- `get_project_git_status(project_id) -> ProjectGitStatus { git_initialized }`.
- `remove_project_git(project_id) -> Project` — deletes only `{projectFolder}/.git` and clears `use_git`/`git_repository_url`/`git_push_on_save`.

## 8. Definition of Done

- [x] Git availability/bootstrap/push/remove behave as specified.
- [x] No destructive rollback on git failures.
- [x] `cargo check`/`cargo test` pass.

## 11. Affected Files and Modules

- `tauri-pylot/src-tauri/src/models/git.rs` (`ProjectGitStatus`)
- `tauri-pylot/src-tauri/src/services/git_service.rs` (safe git command runner, bootstrap, push, remove-git, metadata checks)
- `tauri-pylot/src-tauri/src/services/projects_service.rs` (bootstrap integration in create/update, `get_project_git_status`, `remove_project_git`, managed folder helper)
- `tauri-pylot/src-tauri/src/commands/projects_commands.rs` (`get_project_git_status`, `remove_project_git`, update passes projects root)
- `tauri-pylot/src-tauri/src/lib.rs` (command registration)
- `tauri-pylot/src-tauri/src/tests/projects_crud_tests.rs` (updated update signatures, new git tests)

## 12. Testing Information

Executed on 2027-01-01 from `tauri-pylot/src-tauri`:

- `cargo test` — 41 passed, 0 failed (git integration tests execute against the local git 2.52.0; they return early if git is unavailable).
- `cargo check` — passed.
- Frontend build not affected by SCRUM-10 (no frontend changes); manual desktop verification pending in SCRUM-9 UI.

## 9. Dependencies and Related Issues

- Parent: SCRUM-7. Depends on SCRUM-8. UI in SCRUM-9.

## 10. Additional Considerations

- System git/auth/network/remote state varies; surface errors safely.
- No shell interpolation; use arg arrays.
- Windows paths handled safely.
