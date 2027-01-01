# SCRUM-9 - Project create/edit UI, validation, and delete actions

## Metadata

- **Jira:** [SCRUM-9](https://victorvelaslst-1798727921483.atlassian.net/browse/SCRUM-9)
- **Type:** Historia (Story)
- **Status:** Por hacer
- **Parent:** [SCRUM-7](https://victorvelaslst-1798727921483.atlassian.net/browse/SCRUM-7)
- **Created:** 2026-12-31 (Jira)
- **Last Updated:** 2026-12-31

> Jira sync note: Created in Jira as Historia (Story) SCRUM-9 (status: Por hacer), assigned to Victor Velasquez, label `App`, priority Medium, sprint SCRUM Sprint 0.

## 1. Requirement

Build create/edit/delete project UI in `tauri-pylot` using reusable form and confirmation components.

## 2. Context

Current UI: projects list only. Needs routes `/projects/new` and `/projects/{projId}/` (router `/projects/:projectId`).

## 3. Functional Requirements

1. Top-right "New project" button on projects list navigates to `/projects/new`.
2. Create form Basics card: name, alias auto-filled kebab-case from name (editable), description (max 500), thumbnail picker + preview, project type select, Use git toggle.
3. Type options: Web app - Django, Web app - Flask, Web API - FastAPI, Data science / notebooks, ML - TensorFlow, ML - PyTorch, Automation / script, Python package/library, Other.
4. Use git disabled with helper text when git not installed.
5. When Use git checked, show Git card: repository URL + "Push on save" checkbox.
6. Submit create persists via backend; success returns/refreshes list.
7. Validation errors: red border + inline label near field.
8. Edit page reuses form. Project type visible but read-only.
9. Edit git behavior:
   - no `.git`: Use git enabled/unchecked (if git installed), Git section hidden/empty until checked.
   - `.git` exists: Git section shown but fully disabled (including Use git), "Push on save" hidden/unchecked, red "Remove git" button.
10. "Remove git" confirmation removes only `.git` via backend.
11. Delete from update page bottom danger zone (not create) and list `...` menu Delete action.
12. Delete confirmation: "Are you sure you want to delete this project?"; success notification; folder-stuck warning message.

## 4. Business Rules and Decisions

- Q13/G5=D: `@tanstack/vue-form` (dep approval required). Required name/type/repo URL when Use git. Alias required kebab-case auto-derived/editable. Name+alias unique case-sensitive (trimmed). Description max 500.
- Q14=A: reusable delete confirm/dialog for list menu and update page.
- Q10=A: git availability checked on form load.
- Q11=A: remove git only deletes `.git`.
- Q12=A: delete warning when folder stuck.

## 5. Technical Approach

- Add routes/views/components (`ProjectForm`, Git card, thumbnail picker, actions menu, delete dialog).
- Typed service wrappers for new commands.
- No inline styles; follow `design.md`.

## 6. Proposed Implementation

```ts
export interface ProjectFormValues { name: string; alias: string; description: string; thumbnailSourcePath: string | null; projectType: ProjectType; useGit: boolean; gitRepositoryUrl: string; gitPushOnSave: boolean; }
```

## 7. Implementation Checklist

- [ ] Add/approve `@tanstack/vue-form`.
- [ ] Routes + views.
- [ ] Reusable form + validators + alias auto-fill.
- [ ] Thumbnail picker/preview.
- [ ] Git section states.
- [ ] Create/update flows.
- [ ] Remove git flow.
- [ ] Delete menu + danger zone + confirm/notifications.
- [ ] Accessibility/focus/keyboard.

## 8. Definition of Done

- Flows work as specified; field-level validation shown.
- `bun run build` passes.

## 9. Dependencies and Related Issues

- Parent: SCRUM-7. Depends on SCRUM-8 and SCRUM-10.

## 10. Additional Considerations

- File picker may require narrowly scoped Tauri dialog capability/command.
