# SCRUM-9 - Project create/edit UI, validation, and delete actions

## Metadata

- **Jira:** [SCRUM-9](https://victorvelaslst-1798727921483.atlassian.net/browse/SCRUM-9)
- **Type:** Historia (Story)
- **Status:** En curso
- **Parent:** [SCRUM-7](https://victorvelaslst-1798727921483.atlassian.net/browse/SCRUM-7)
- **Created:** 2026-12-31 (Jira)
- **Last Updated:** 2027-01-01

> Jira sync note: Created in Jira as Historia (Story) SCRUM-9 (status: Por hacer), assigned to Victor Velasquez, label `App`, priority Medium, sprint SCRUM Sprint 0. Transitioned to En curso on 2027-01-01 for implementation.

## 1. Requirement

Build create/edit/delete project UI in `tauri-pylot` using reusable form and confirmation components.

## 2. Context

Current UI: projects list only. Needs routes `/projects/new` and `/projects/{projId}/` (router `/projects/:projectId`).

## 3. Functional Requirements

1. Top-right "New project" button on projects list navigates to `/projects/new`.
2. Create form Basics card: name, alias auto-filled kebab-case from name (read-only; cleared when name is cleared), description (max 500), thumbnail picker + preview, project type select, Use git toggle.
3. Type options: Web app - Django, Web app - Flask, Web API - FastAPI, Data science / notebooks, ML - TensorFlow, ML - PyTorch, Automation / script, Python package/library, Other.
4. Use git disabled with helper text when git not installed.
5. When Use git checked, show Git card: repository URL + "Push on save" checkbox.
6. Submit create persists via backend; success returns/refreshes list.
7. Validation errors: red border + inline label near field.
8. Edit page reuses form. Project type and alias visible but read-only (alias stays fixed at its created value and is not re-derived when name changes).
9. Edit git behavior:
   - no `.git`: Use git enabled/unchecked (if git installed), Git section hidden/empty until checked.
   - `.git` exists: Git section shown but fully disabled (including Use git), "Push on save" hidden/unchecked, red "Remove git" button.
10. "Remove git" confirmation removes only `.git` via backend.
11. Delete from update page bottom danger zone (not create) and list `...` menu Delete action.
12. Delete confirmation: "Are you sure you want to delete this project?"; success notification; folder-stuck warning message.
13. List/grid card `...` menu offers Reveal (opens managed project directory), Update (opens edit page), and Delete; card name and thumbnail are non-interactive; actions menu is not clipped by card bounds. Edit header also offers "Reveal in file explorer". All routes share the same page dimensions, header, and footer via `AppLayout`.

## 4. Business Rules and Decisions

- Q13/G5=D: `@tanstack/vue-form` (dep approval required). Required name/type/repo URL when Use git. Alias required kebab-case, auto-derived and read-only on create (clearing the name clears the alias, no `"project"` fallback; required validation blocks submit while empty). On edit the alias is fixed at its created value and never re-derived from name changes (the managed directory is never renamed). Name+alias unique case-sensitive (trimmed). Description max 500.
- Q14=A: reusable delete confirm/dialog for list menu and update page.
- Q10=A: git availability checked on form load.
- Q11=A: remove git only deletes `.git`.
- Q12=A: delete warning when folder stuck.
- Approved dependencies: `@tanstack/vue-form@1.33.6` and `@tauri-apps/plugin-dialog@2.9.0`; Rust `tauri-plugin-dialog = "2"` registered in `lib.rs`.
- Thumbnail preview: official dialog plugin (`dialog:allow-open` capability) + narrow Rust command `preview_project_thumbnail(source_path) -> String` returning a validated base64 data URL (reuses thumbnail extension/100 MB validation; no broad FS/asset protocol).
- Validation: tanstack field validators mirror backend rules; backend prefixed errors (`name:`, `alias:`, `description:`, `git_repository_url:`, `thumbnail:`) map to form fields via `mapBackendError`.
- Edit git state: `.git` present locks Use git + Git fields and hides Push on save while preserving stored git settings on update; no `.git` leaves Use git unchecked/editable and hides Git card until enabled.
- Create defaults project type to `other` (still required/validated); edit shows type disabled/read-only.
- `Project was saved locally` backend errors are notified and the view reloads/navigates so retry cannot duplicate the saved project.
- Reveal in file explorer (edit/update view only): calls narrow Rust command `open_project_folder(project_id) -> ()`, which resolves the project record, validates the managed folder boundary via `resolve_managed_project_dir`, and opens the folder with `tauri_plugin_opener::open_path`. Missing/outside folders return clear errors shown as notifications.
- Shared route layout (`AppLayout.vue`): all three routes use the same `max-w-7xl` page dimensions, shared header (eyebrow/title/description + `header-actions` slot for page-specific actions), and shared footer. Since `SCRUM-11`, `AppLayout` renders inside the global `AppShell` right-hand scrolling column next to the persistent left sidebar (mobile shows a simple top header bar above the content, with the menu button). `BackToProjectsLink.vue` provides the consistent back action and remains alongside the sidebar. Forms use responsive two-column field grids inside the shared width to avoid stretched single-column inputs.

## 5. Technical Approach

- Add routes/views/components (`ProjectForm`, Git card, thumbnail picker, actions menu, delete dialog).
- Typed service wrappers for new commands.
- No inline styles; follow `design.md`.

## 6. Proposed Implementation

```ts
export interface ProjectFormValues { name: string; alias: string; description: string; thumbnailSourcePath: string | null; projectType: ProjectType; useGit: boolean; gitRepositoryUrl: string; gitPushOnSave: boolean; }
```

## 7. Implementation Checklist

- [x] Add/approve `@tanstack/vue-form`.
- [x] Routes + views (`/projects/new`, `/projects/:projectId`).
- [x] Reusable form + validators + alias auto-fill.
- [x] Thumbnail picker/preview (dialog plugin + Rust preview command).
- [x] Git section states (create/edit/initialized/unavailable).
- [x] Create/update flows.
- [x] Remove git flow (confirm + backend `.git` removal).
- [x] Actions menu (Reveal/Update/Delete) not clipped by card overflow; delete menu + danger zone + confirm/notifications.
- [x] Accessibility/focus/keyboard (labels, aria-invalid/describedby, dialog focus trap/Escape, menu keyboard).
- [x] Alias readonly; create derives from name (empty name clears alias), edit keeps alias fixed.
- [x] Shared `AppLayout` with consistent width/header/footer and header action slots across all routes.
- [x] "Reveal in file explorer" on edit header and "Reveal" option in list/grid card actions menu, backed by validated `open_project_folder` command.

## 8. Definition of Done

- [x] Flows work as specified; field-level validation shown.
- [x] `bun run build` passes.

## 9. Acceptance Criteria Coverage (implemented; manual desktop verification pending)

- List header has `New project` link to `/projects/new`; card name and thumbnail are non-interactive. Card `...` menu provides Reveal, Update, Delete; Update navigates to `/projects/:projectId`.
- Create Basics includes name and read-only auto-derived alias (cleared when name is cleared); edit shows the fixed alias (cannot change after creation and stays unchanged when the name changes). Both include description counter/500 limit, thumbnail picker/preview, all 9 project types, Use git toggle with availability helper and disabled state when Git is missing.
- All three routes render inside the shared `AppLayout`: same page width, header structure (with page-specific action slot), and footer.
- Use git checked reveals Git card with URL + Push on save; URL required when enabled.
- Field errors use red border + inline message; backend field-prefixed errors map to the matching field.
- Edit disables project type; no `.git` starts unchecked with Git card hidden until checked; existing `.git` locks Git controls, hides Push on save, and shows red Remove git with confirmation. Edit header shows "Reveal in file explorer" and each list/grid card `...` menu offers Reveal (disabled when `project_dir` is absent), Update (opens edit page), and Delete; create view has no reveal action. Cards do not hide the menu when its dropdown extends past card bounds.
- Delete is available from card `...` menu and edit danger zone; confirmation copy is `Are you sure you want to delete this project?`; success/warning notifications render in the global stack.

## 11. Affected Files and Modules

- `tauri-pylot/src-tauri/src/services/projects_service.rs` (`preview_thumbnail_data_url`, `open_project_folder`)
- `tauri-pylot/src-tauri/src/commands/projects_commands.rs` (`preview_project_thumbnail`, `open_project_folder`)
- `tauri-pylot/src-tauri/src/lib.rs` (`tauri_plugin_dialog::init()`, preview/open command registration)
- `tauri-pylot/src-tauri/capabilities/default.json` (`dialog:allow-open`)
- `tauri-pylot/src-tauri/src/tests/projects_crud_tests.rs` (preview/open-folder helper tests)
- `tauri-pylot/package.json` / `bun.lock` (`@tanstack/vue-form`, `@tauri-apps/plugin-dialog`)
- `tauri-pylot/src-tauri/Cargo.toml` / `Cargo.lock` (`tauri-plugin-dialog`)
- `tauri-pylot/src/types/projects.ts` (v2 Project fields, project types/options, inputs, git/delete results, form values)
- `tauri-pylot/src/services/projects.ts` (typed wrappers for project CRUD, git status/availability/remove, thumbnail preview, dialog picker)
- `tauri-pylot/src/utils/projectForm.ts` (alias derivation, validators, backend error mapping)
- `tauri-pylot/src/composables/useNotifications.ts`
- `tauri-pylot/src/components/ui/ConfirmDialog.vue`, `NotificationStack.vue`
- `tauri-pylot/src/components/layout/AppLayout.vue`, `BackToProjectsLink.vue` (shared route layout, header/footer, slots)
- `tauri-pylot/src/components/projects/ProjectForm.vue`, `GitSettingsCard.vue`, `ThumbnailPicker.vue`, `ProjectActionsMenu.vue`, `ProjectCard.vue`
- `tauri-pylot/src/views/ProjectCreateView.vue`, `ProjectEditView.vue`, `ProjectsView.vue`
- `tauri-pylot/src/router/index.ts`
- `tauri-pylot/src/App.vue`
- `tauri-pylot/src/assets/css/main.css` (adds success/warning tokens from `design.md`)

## 12. Testing Information

Executed on 2027-01-01 from `tauri-pylot`:

- `bun run build` (`vue-tsc --noEmit && vite build`) — passed (re-run after card menu/overflow fix).
- `cargo test` from `tauri-pylot/src-tauri` — 43 passed, 0 failed (including preview thumbnail and open-folder validation tests).
- Manual desktop click-through pending (requires `bun run tauri dev` interactive session).

## 13. Dependencies and Related Issues

- Parent: SCRUM-7. Depends on SCRUM-8 and SCRUM-10 (both completed).
- Related: `SCRUM-11` adds the global left sidebar shell around all routes (including `/projects/new` and `/projects/:projectId`) and keeps the Back to Projects link; layout scoped to the shell's right-hand content column.

## 14. Additional Considerations

- File picker does not expose arbitrary frontend paths to the backend for persistence; only the narrow preview command reads the selected path and returns a validated data URL.
- Existing `design.md` legal/semantic tokens reused; success/warning tokens added to Tailwind theme for notifications.
