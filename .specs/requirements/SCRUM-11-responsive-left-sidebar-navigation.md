# Add responsive left sidebar navigation for My projects, Settings, and About Pylot

## Metadata

- **Jira:** [SCRUM-11](https://victorvelaslst-1798727921483.atlassian.net/browse/SCRUM-11)
- **Type:** Historia (Story)
- **Status:** En curso (In Progress) — Jira transitioned to "En curso"; awaiting user review/acceptance
- **Parent:** None
- **Created:** 2027-01-02T10:23-05:00
- **Last Updated:** 2027-01-02 (implementation pass; automated build passed, manual desktop/responsive verification pending)

## 1. Requirement

Original user request:

> I need a lateral menu to navigate across the pages on this application. For now, this menu only should have two items: My projects (current main view) Settings and About Pylot. Don't forget this menu should be responsive. And the current layout should be aligned to the right side. So the left menu bar just covers the left side of the screen

The request enumerates three destinations even though it says "two items". Clarification confirmed the sidebar has three items: **My projects** (current main view), **Settings**, and **About Pylot**. The existing page layout must move to the right so the left sidebar occupies the left side of the application window.

## 2. Context

- Affected project: `tauri-pylot/` (Tauri 2 + Vue 3 + TypeScript + Vite + Tailwind CSS v4; separate nested git repository).
- Implementation lives on branch `feat/SCRUM-11-responsive-left-sidebar-navigation` (created in both the root docs repo and `tauri-pylot` from `main`).
- Verified implemented structure after this ticket:
  - `tauri-pylot/src/App.vue` renders `<AppShell />` (which wraps `<RouterView />`) and `<NotificationStack />`.
  - `tauri-pylot/src/components/layout/AppShell.vue` provides the shell context, renders the fixed full-height left sidebar next to the right content column, renders a mobile-only top header bar (`md:hidden`, menu button + "PyLot" wordmark) above the right column's scrolling content, locks content scroll while the mobile drawer is open, and closes the mobile drawer via `matchMedia("(min-width: 768px)")` when widening to desktop.
  - `tauri-pylot/src/components/layout/AppSidebar.vue` renders the desktop `<aside>` (240px/64px) and the mobile overlay drawer (`Teleport` to `body`, backdrop, close button, Escape/backdrop/navigation dismissal, focus trap/restore).
  - `tauri-pylot/src/components/layout/AppSidebarNav.vue` renders the brand (PyLot/P monogram), the `RouterLink` destinations derived from route metadata, active-state matching (route `activeNav` group or own route name), `aria-current="page"`, collapsed labels/tooltips, and the desktop collapse toggle at the bottom.
  - `tauri-pylot/src/composables/useAppShell.ts` exposes the typed `APP_SHELL_KEY` injection key and `provideAppShell`/`useAppShell` helpers with in-memory `desktopCollapsed`/`mobileOpen` refs.
  - `tauri-pylot/src/icons/lucide.ts` registers only the required Lucide icons locally through `@iconify/vue/offline` (`addIcon`), sourced from `@iconify-json/lucide/icons.json`; no Iconify network/API calls occur.
  - `tauri-pylot/src/components/layout/AppLayout.vue` now uses `min-h-full` inside the shell's scroll container (its header has no menu button; the mobile menu trigger lives in the shell's mobile top header bar with `aria-label`, `aria-expanded`, `aria-controls="app-mobile-navigation"`).
  - `tauri-pylot/src/router/index.ts` registers `/settings` (`settings`) and `/about` (`about`) alongside `/`, `/projects/new`, `/projects/:projectId`, and the catch-all redirect, and is the single source of truth for navigation through typed `RouteMeta` (`inMenu`, `navLabel`, `navIcon`, `navOrder`, `activeNav`). `src/router/navigation.ts` exposes `getNavigationItems(routes)` to build the sidebar items from that metadata.
  - `tauri-pylot/src/views/SettingsView.vue` and `AboutView.vue` render minimal `AppLayout` placeholders; `ProjectsView.vue` passes `title="My projects"`.
  - `tauri-pylot/src/main.ts` imports `./icons/lucide` before mounting.
- Constraints from `AGENTS.md`: no database, JSON persistence only, Rust owns file access, no new dependencies without approval, follow `design.md`, no inline styles, preserve existing behavior, update affected documentation.
- Jira project `SCRUM` supports `Epic`, `Historia`, `Tarea`, and `Subtask`. This requirement is a standalone `Historia`; no Epic decomposition is needed.

## 3. Functional Requirements

1. A shared application shell renders a persistent left sidebar for all routes: `/`, `/projects/new`, `/projects/:projectId`, `/settings`, and `/about`.
2. The sidebar contains exactly three navigation items in this order:
   - **My projects** with a Lucide icon, navigating to `/`.
   - **Settings** with a Lucide icon, navigating to `/settings`.
   - **About Pylot** with a Lucide icon, navigating to `/about`.
3. The sidebar is rendered on the left; the existing page layout is aligned to the right and occupies the remaining window width.
4. The sidebar spans the full window height and stays fixed while the right-hand content column scrolls independently. The header, main content, and footer remain inside the right-hand content column; the footer stays at the bottom of that column.
5. The existing content container behavior is preserved in the right column (centered `max-w-7xl` layout with existing padding).
6. The main projects view page heading changes from "Projects" to **"My projects"** to match the navigation label. Existing list functionality is unchanged.
7. Active navigation state:
   - **My projects** is visually active on `/`, `/projects/new`, and `/projects/:projectId`.
   - **Settings** is visually active on `/settings`.
   - **About Pylot** is visually active on `/about`.
   - The active item is communicated accessibly with `aria-current="page"` (in addition to visual styling).
8. Desktop behavior (`>= 768px`, Tailwind `md` breakpoint):
   - Sidebar is expanded by default at 240px wide (`w-60`).
   - Expanded sidebar shows a compact **PyLot** wordmark at the top.
   - A collapse/expand toggle at the bottom of the sidebar switches between the 240px expanded sidebar and a 64px-wide (`w-16`) icon-only rail.
   - In the collapsed rail, the top brand is a **"P"** monogram, navigation items show only icons, and each item has an accessible name and tooltip/title.
   - Collapse state is in-memory only and resets to expanded on each app launch.
9. Mobile behavior (`< 768px`):
   - Sidebar is hidden by default and replaced by a simple full-width top header bar (56px tall, `bg-surface`, bottom border) at the top of the right column, containing a bordered hamburger/menu button and the "PyLot" wordmark. The top bar remains fixed above the independently scrolling content below it.
   - The menu button opens the sidebar as an overlay drawer from the left with a backdrop.
   - The drawer can be closed by its close button, clicking the backdrop, pressing `Escape`, or selecting a navigation item; selecting a destination navigates and closes the drawer.
   - Background content does not scroll while the drawer is open; keyboard focus is moved into the drawer and kept within the open drawer.
   - When the window widens to `>= 768px`, the mobile drawer closes and the desktop sidebar presentation is shown.
   - Mobile/drawer state is not persisted.
10. `/settings` renders a minimal Settings placeholder page using the shared layout with title "Settings" and a short description that settings will be available in a future update.
11. `/about` renders a minimal About Pylot placeholder page using the shared layout with title "About Pylot" and a short description that detailed About information will be added later.
12. Existing Back to Projects link on project create/edit pages is kept alongside the sidebar.
13. All navigation controls are keyboard accessible with visible focus indicators; icons are decorative (`aria-hidden`) where visible text or an accessible label exists; semantic navigation/dialog markup is used.
14. The layout avoids horizontal overflow at small window sizes and preserves usability across window resizing.
15. No inline styles are introduced; styling uses Tailwind utilities and existing `design.md` tokens.

## 4. Business Rules and Decisions (Confirmed)

- **Issue structure:** Single Jira `Historia` (`SCRUM-11`) in the `SCRUM` project. No Epic decomposition.
- **Settings and About scope:** Add `/settings` and `/about` routes with minimal placeholder views; full content is deferred to future tickets.
- **Sidebar coverage:** Show the sidebar on all routes, including `/projects/new` and `/projects/:projectId`; keep the existing Back to Projects link.
- **Responsive pattern:** Expanded 240px sidebar with collapse toggle to a 64px icon-only rail on desktop; below 768px hide the sidebar and use an overlay drawer opened from a menu button.
- **Branding:** Expanded top shows the "PyLot" wordmark; collapsed rail shows a "P" monogram; expand/collapse toggle sits at the bottom of the sidebar.
- **Layout/scrolling:** Fixed full-height sidebar; header/content/footer live in the right column, which scrolls independently; footer stays in the content column.
- **Main view heading:** Rename the main view heading to "My projects" to match the sidebar item.
- **Active state on subpages:** "My projects" stays highlighted on create/edit project routes; Settings and About highlight only on their own routes.
- **State persistence:** Collapsed/expanded and mobile drawer states are not persisted between sessions.
- **About placeholder:** Minimal title + short description only (no app version or tech info in this ticket).
- **Icon implementation:** Use Iconify for Vue with locally bundled Lucide icon data, so the desktop app works offline with no runtime Iconify API requests. Add `@iconify/vue` and `@iconify-json/lucide`; register only the required icons locally.
- **No new design language:** Reuse `design.md` color, spacing, typography, border, and focus tokens; update `design.md` to document the new sidebar navigation pattern.
- **Jira metadata:** Historia SCRUM-11, priority Medium, label `App`, assignee Victor Velasquez, added to active sprint `SCRUM Sprint 0`.

## 5. Technical Approach (Implemented)

- **Dependencies (approved):** `@iconify/vue@5.0.6` dependency and `@iconify-json/lucide@1.2.171` dev dependency added with `bun`; `bun.lock` updated. Imports use `@iconify/vue/offline` only.
- **Local icon registry:** `src/icons/lucide.ts` registers `lucide:folder`, `lucide:settings`, `lucide:info`, `lucide:menu`, `lucide:x`, `lucide:panel-left-close`, `lucide:panel-left-open` with bodies copied from `@iconify-json/lucide/icons.json` (24×24). Imported once from `src/main.ts`; no Iconify API/network requests.
- **Global app shell:** `AppShell.vue` renders `flex h-screen overflow-hidden bg-bg` with `AppSidebar` on the left and a `min-w-0 flex-1 flex-col` right column. The right column contains a mobile-only top header bar (`md:hidden`, 56px tall, `bg-surface`, bottom border) with the menu button and "PyLot" wordmark, followed by a `min-h-0 flex-1` scroll region that switches between `overflow-y-auto` and `overflow-hidden` (scroll lock while the mobile drawer is open) and hosts `<RouterView />`. It provides shell state via `provideAppShell()` and listens to `matchMedia("(min-width: 768px)")` to close the drawer on desktop width (listener cleaned up on unmount).
- **Sidebar:** `AppSidebar.vue` renders the desktop `<aside>` (`hidden md:flex md:flex-col`, `w-60`/`w-16`, `transition-[width]`) and a teleported mobile drawer (`role="dialog"`, `aria-modal="true"`, backdrop, close button). The drawer traps Tab focus, moves focus to the close button on open, restores focus on close, closes on Escape/backdrop/navigation, and is hidden at `md` and above.
- **Navigation content:** `AppSidebarNav.vue` no longer duplicates the menu configuration; it calls `getNavigationItems(router.getRoutes())` so the sidebar is built from the router's route metadata (`inMenu: true` routes in `navOrder`, with `navLabel`/`navIcon`). Non-menu routes (`/projects/new`, `/projects/:projectId`, catch-all) set `inMenu: false`; project create/edit routes use `activeNav: "projects"` so "My projects" stays active. The nav component renders `RouterLink` entries with active styling (`bg-surface-secondary text-text-primary` + left `bg-primary` indicator + `aria-current="page"`), collapsed accessible labels/titles, brand wordmark/monogram link, and the bottom desktop collapse toggle (`lucide:panel-left-close` / `lucide:panel-left-open`, `aria-expanded`).
- **Layout adjustment:** `AppLayout.vue` uses `min-h-full` (fits the scroll container) and preserves the header/main/footer and `max-w-7xl` content. The mobile-only menu trigger (`md:hidden`) is rendered in the shell's mobile top header bar with `aria-label="Open navigation menu"`, `:aria-expanded="mobileOpen"`, `aria-controls="app-mobile-navigation"`.
- **Routes/views:** `/settings` (`SettingsView.vue`) and `/about` (`AboutView.vue`) added; placeholder views use `AppLayout` with title/description only. `ProjectsView.vue` title is "My projects". Existing routes, BackToProjectsLink, and list/create/edit/delete behavior unchanged.
- **Styling:** Existing Tailwind theme tokens only (`bg-bg`, `bg-surface`, `bg-surface-secondary`, `border-border`, `text-text-primary`, `text-text-secondary`, `text-text-muted`, `primary`, `focus-visible:ring-primary/20`); no inline styles except the existing backdrop pattern reused from `ConfirmDialog.vue`. `design.md` section 5.4 documents the sidebar pattern.
- **No backend/Rust changes:** No JSON persistence, Rust commands, or Tauri capability changes; no sidebar state persistence.

### Affected Files and Modules

Created in `tauri-pylot`:
- `src/icons/lucide.ts`
- `src/composables/useAppShell.ts`
- `src/components/layout/AppShell.vue`
- `src/components/layout/AppSidebar.vue`
- `src/components/layout/AppSidebarNav.vue`
- `src/router/navigation.ts` (builds sidebar items from route metadata)
- `src/views/SettingsView.vue`
- `src/views/AboutView.vue`

Modified in `tauri-pylot`:
- `src/App.vue` (renders `AppShell` around routed view)
- `src/main.ts` (imports `./icons/lucide`)
- `src/router/index.ts` (adds `/settings`, `/about`; typed route meta navigation config as single source of truth)
- `src/components/layout/AppLayout.vue` (`min-h-full` shell-scoped height; mobile menu trigger moved to `AppShell`'s mobile top header bar)
- `src/views/ProjectsView.vue` (title "My projects")
- `package.json`, `bun.lock` (`@iconify/vue`, `@iconify-json/lucide`)

Root repository:
- `design.md` (left sidebar navigation pattern documented)
- `.specs/requirements/SCRUM-11-responsive-left-sidebar-navigation.md` (this spec)
- `.specs/requirements/SCRUM-6-project-list-main-view.md` (reconciled app shell/main view heading)
- `.specs/requirements/SCRUM-9-project-create-edit-delete-ui.md` (reconciled shared layout note)

## 6. Testing and Verification

- `bun run build` in `tauri-pylot` (`vue-tsc --noEmit && vite build`) — passed (2027-01-02) after all changes.
- No automated test suite exists for the frontend in this project; no test framework was introduced.
- Manual verification pending (requires `bun run tauri dev` interactive session):
  - Desktop (`>= 768px`): sidebar expanded 240px with PyLot wordmark; collapse/expand to 64px rail with "P" monogram, icon-only items with titles/labels; active states on `/`, `/projects/new`, `/projects/:projectId`, `/settings`, `/about`; independent right-column scrolling and footer position.
  - Mobile (`< 768px`): sidebar hidden, simple top header bar with menu button and "PyLot" wordmark opens drawer; close via close button, backdrop, Escape, and navigation; background scroll lock; focus moves into and stays within drawer; widening to desktop closes drawer; no horizontal overflow.
  - Keyboard focus visibility and offline icon rendering (no Iconify network requests).

## 7. Implementation Checklist

- [x] Add `@iconify/vue` (dependency) and `@iconify-json/lucide` (dev dependency) with `bun`; update `bun.lock`.
- [x] Add local offline Lucide icon registration for the required icons using `@iconify/vue/offline`; verify no runtime Iconify API requests (offline entry point used; icons registered locally).
- [x] Create the global app shell with fixed full-height left sidebar and independently scrolling right content column; update `App.vue`/`AppLayout.vue`.
- [x] Create the sidebar navigation with My projects, Settings, and About Pylot links, Lucide icons, active-state matching, `aria-current`, and accessible labels/tooltips.
- [x] Implement desktop 240px expanded / 64px collapsed toggle at sidebar bottom with PyLot wordmark and collapsed "P" monogram; keep collapse state in memory only.
- [x] Implement mobile (<768px) hidden-by-default sidebar as an overlay drawer with a mobile top header bar (menu trigger), backdrop/close/Escape/navigation dismissal, scroll lock, focus handling, and `matchMedia` close on desktop width.
- [x] Add `/settings` and `/about` routes and minimal placeholder views using `AppLayout`.
- [x] Rename the main projects view heading to "My projects" and keep the Back to Projects link on create/edit pages.
- [x] Apply only existing `design.md` tokens and accessible focus/hover/active styles; no inline styles.
- [x] Update `design.md` with the sidebar navigation pattern (dimensions, breakpoint, behavior, states).
- [x] Keep this specification and `SCRUM-6-project-list-main-view.md` reconciled with the implemented main view title and global app shell.
- [ ] Run `bun run build` in `tauri-pylot` (typecheck + build) and manually verify sidebar behavior at desktop and mobile window sizes. (`bun run build` passed; manual interactive verification pending.)

## 8. Definition of Done

- Sidebar appears on all routes with exactly My projects, Settings, and About Pylot destinations; active states are correct on `/` and project create/edit routes.
- Existing layout is shifted to the right with the sidebar full-height on the left; header/main/footer remain in the right content column and scroll correctly; footer stays in the content column.
- Desktop sidebar expands to 240px with "PyLot" wordmark and collapses to 64px icon rail with "P" monogram via the bottom toggle; state resets on restart.
- Below 768px the sidebar is hidden by default and opens as a functional accessible overlay drawer from the header menu button; all dismissal paths work; drawer closes when widening to desktop.
- `/settings` and `/about` render minimal placeholder pages; main view heading reads "My projects"; Back to Projects link remains on create/edit pages.
- All existing project list/create/edit/delete functionality continues to work; no Rust/backend or persistence changes.
- Icons render offline through Iconify with local Lucide data; no Iconify network requests occur.
- `design.md` and the relevant `.specs/requirements/` specs are updated to match the implemented behavior; no outdated statements remain.
- `bun run build` passes; responsive/keyboard/scroll/drawer behavior is verified in the desktop app (pending manual verification).

## 9. Dependencies and Related Issues

- **Baseline:** `SCRUM-6` (project list main view) is completed and provides the current `/` view and router setup.
- **Related issues:** Project create/edit routes come from `SCRUM-7` children (`SCRUM-9`). `SCRUM-11` is a standalone Historia with no parent Epic.
- **Related specs reconciled:** `.specs/requirements/SCRUM-6-project-list-main-view.md`, `.specs/requirements/SCRUM-9-project-create-edit-delete-ui.md`, and `design.md`.
- **Approved dependencies:** `@iconify/vue` and `@iconify-json/lucide` only. Do not add other icon or UI libraries.
- **Offline constraint:** Tauri desktop must not depend on external icon APIs; use `@iconify/vue/offline` with locally registered Lucide data.

## 10. Additional Considerations

- **Risks verified by build only:** Changing `AppLayout` from viewport-wrapped to shell-scoped height can affect short/long pages and dialogs; neck-level scroll, sticky footer, modals, and notifications need interactive manual verification. Do not break existing `/projects/:projectId` route matching or project list query-string behavior.
- **Explicit non-goals:** Full Settings/About content, sidebar state persistence, localStorage/JSON preference storage, new backend commands, Tauri capability changes, and automated test framework introduction (project currently has no test suite).
- **Verification limitation:** `bun run build` verifies typecheck and production bundle; desktop/responsive behavior must be verified manually in the running app.
- **Jira synchronization:** Transitioned `SCRUM-11` from "Por hacer" to "En curso" via Jira MCP before implementation. Issue remains "En curso"; it must not be transitioned to "Finalizado" until the user accepts the implementation.
