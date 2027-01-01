# SCRUM-10 - Optional Git bootstrap, push-on-save, and remove-git flow

## Metadata

- **Jira:** [SCRUM-10](https://victorvelaslst-1798727921483.atlassian.net/browse/SCRUM-10)
- **Type:** Historia (Story)
- **Status:** Por hacer
- **Parent:** [SCRUM-7](https://victorvelaslst-1798727921483.atlassian.net/browse/SCRUM-7)
- **Created:** 2026-12-31 (Jira)
- **Last Updated:** 2026-12-31

> Jira sync note: Created in Jira as Historia (Story) SCRUM-10 (status: Por hacer), assigned to Victor Velasquez, label `App`, priority Medium, sprint SCRUM Sprint 0.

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

- [ ] Rust git service + safe command runner.
- [ ] `check_git_available` command.
- [ ] Integrate bootstrap into create flow.
- [ ] Integrate bootstrap into update no-git->git flow.
- [ ] README create-if-missing (type-specific <=4 lines).
- [ ] Push-on-save.
- [ ] Remove-git command/service (only `.git`).
- [ ] Actionable error mapping (G4).
- [ ] Rust tests for helpers/path validation; document integration limits.

## 8. Definition of Done

- Git availability/bootstrap/push/remove behave as specified.
- No destructive rollback on git failures.
- `cargo check`/`cargo test` pass.

## 9. Dependencies and Related Issues

- Parent: SCRUM-7. Depends on SCRUM-8. UI in SCRUM-9.

## 10. Additional Considerations

- System git/auth/network/remote state varies; surface errors safely.
- No shell interpolation; use arg arrays.
- Windows paths handled safely.
