---
name: implement-ticket
description: >
  Implement Jira issues by analyzing their requirements, project specifications,
  architecture, and existing codebase. Plan and execute implementation,
  manage Git branches, maintain Jira and local documentation, write appropriate
  tests, and verify that the implementation follows project conventions and
  software engineering best practices.
---

# Implement Ticket

## 1. Purpose

This skill is responsible for implementing software requirements associated
with an existing Jira issue.

It must analyze the issue, understand the project context, validate its
requirements, identify potential conflicts, prepare the appropriate Git branch,
implement the requested functionality, execute relevant tests, and maintain
Jira and project documentation.

The skill must work as an engineering agent, not merely as a code generator.

Its responsibilities include:

- Understanding the Jira issue and its acceptance criteria.
- Reviewing project architecture, specifications, and existing code.
- Identifying missing information, inconsistencies, and technical risks.
- Requesting approval before changing established business rules or important
  technical decisions.
- Preparing and switching to the appropriate Git branch.
- Implementing the approved requirements.
- Maintaining automated tests and project documentation.
- Synchronizing Jira with local specifications.
- Reporting implementation results accurately.

## 2. Input

The skill receives a Jira issue key as its primary input.

Example:

`implement-ticket PYLOT-101`

The issue key must be used to retrieve the corresponding Jira issue through
the configured Jira MCP integration.

If the issue key is missing or invalid, ask the user to provide a valid one.

Do not assume that an issue exists or invent its requirements.

## 3. General Principles

The following principles are mandatory throughout the implementation process.

### 3.1. Do not make assumptions

Never invent:

- Business rules.
- Functional requirements.
- Expected application behavior.
- Architectural decisions.
- API contracts.
- Data structures.
- Dependencies.
- Acceptance criteria.

When relevant information is missing, investigate the project context first.

If the information cannot be established from existing documentation or code,
ask the user.

### 3.2. Preserve project consistency

The implementation must respect the existing project's:

- Architecture.
- Technology stack.
- Coding conventions.
- Naming conventions.
- Folder structure.
- Design system.
- Error-handling strategy.
- Security requirements.
- Testing conventions.

Do not introduce a new pattern or dependency when an existing project
convention already solves the problem appropriately.

### 3.3. Maintain traceability

Every implementation change must be traceable to the corresponding Jira issue.

Avoid introducing unrelated improvements or modifying unrelated functionality
under the scope of the current issue.

If an additional change is necessary, explain its relationship to the issue
and obtain approval when it changes scope.

## 4. Context Discovery

Before implementing anything, gather the context required to understand
the project and the Jira issue.

### 4.1. Project instructions

Inspect the available project instructions, including:

- `AGENTS.md`.
- Relevant nested `AGENTS.md` files.
- Existing `README.md` files.
- Project-specific development instructions.
- Relevant agent or tool configuration files.

Follow all applicable instructions.

### 4.2. Project documentation

Inspect relevant documentation, including:

- Architecture documentation.
- Design specifications.
- Technical decisions.
- API documentation.
- Development guides.
- Database or persistence documentation.
- Existing feature specifications.
- Relevant documentation pages.

For this project, the local requirement specifications are stored in:

`.specs/requirements/`

Use the relevant specification associated with the Jira issue.

### 4.3. Source code

Inspect the existing implementation before proposing or writing changes.

Identify:

- Relevant modules and components.
- Existing services and utilities.
- Data models and interfaces.
- Existing APIs.
- Persistence mechanisms.
- Shared components.
- Existing tests.
- Dependencies and integrations.

Do not assume that a component, service, or utility exists without verifying it.

### 4.4. Jira context

Retrieve the Jira issue and inspect:

- Issue key.
- Summary.
- Description.
- Issue type.
- Status.
- Priority.
- Labels.
- Parent or epic.
- Dependencies and linked issues.
- Comments.
- Acceptance criteria.
- Relevant attachments or references.

Inspect related tickets whenever they provide necessary context.

Do not modify unrelated Jira issues without approval.

## 5. Requirement Validation

Before implementation, compare the Jira issue with the corresponding local
specification and the actual project behavior.

Validate:

- Functional requirements.
- Business rules.
- Acceptance criteria.
- Technical approach.
- Dependencies.
- Expected behavior.
- Edge cases.
- Error scenarios.
- Security implications.
- Compatibility requirements.

### 5.1. Missing specifications

If the local specification does not exist:

1. Verify whether the Jira issue contains sufficient information.
2. Determine whether the implementation can proceed without inventing
   requirements.
3. If sufficient information exists, create the corresponding local
   specification before implementation.
4. If relevant information is missing, ask the user for clarification.

The local specification must be stored under:

`.specs/requirements/`

Use a filename that clearly identifies the Jira issue.

### 5.2. Inconsistent specifications

If Jira, the local specification, project documentation, or existing code
contradict one another, do not silently choose one source.

Identify the inconsistency and follow the decision review process described
in the next section.

## 6. Decision Review and Evolution

Business rules, requirements, and technical decisions are not necessarily
permanent.

They may evolve as the project grows.

The agent must be able to identify when an existing decision needs to change,
but it must never change important established decisions without the user's
explicit approval.

### 6.1. Conflict detection

Identify conflicts between:

- New requirements and existing business rules.
- Jira requirements and local specifications.
- Different local specifications.
- Existing application behavior and expected behavior.
- Architecture and proposed implementation.
- Data models and business requirements.
- API contracts and new requirements.
- Security requirements and implementation proposals.
- Related Jira issues.
- Existing documentation and new requirements.

### 6.2. Required approval

Before changing any of the following, notify the user and obtain explicit
approval:

- Business rules.
- Functional requirements.
- Expected application behavior.
- Acceptance criteria.
- Public API contracts.
- Significant data model or persistence decisions.
- Architectural decisions.
- Security-related decisions.
- The scope of another Jira issue.

Do not interpret silence, ambiguous responses, or general permission to
implement a ticket as approval to change these decisions.

### 6.3. Decision clarification

When a conflict or necessary change is identified:

1. Explain the existing decision or behavior.
2. Explain the new requirement or technical conflict.
3. Describe the impact of preserving the existing decision.
4. Present reasonable alternatives.
5. Recommend the most appropriate alternative.
6. Wait for the user's explicit decision.

Whenever possible, provide three suggested alternatives.

The first alternative should be the recommended one.

Include a fourth option:

`Other`

This allows the user to propose a different approach.

Do not proceed with the affected implementation until the user has approved
the necessary change.

### 6.4. Updating approved decisions

After approval:

- Update the relevant Jira issue.
- Update the local specification.
- Update affected documentation.
- Update related specifications when necessary.
- Record the previous decision.
- Record the new decision.
- Explain why the change was necessary.
- Record the user's approval.
- Identify affected Jira issues.
- Search all related specifications for stale or contradictory statements and update them so documentation matches the final behavior.

Keep all affected sources synchronized. No outdated documentation may remain.

### 6.5. Cross-ticket changes

If a decision affects another Jira issue:

1. Inspect the affected issue.
2. Review its current status and implementation state.
3. Explain the impact to the user.
4. Request approval before changing its scope or requirements.

If the affected issue is already Done, do not modify it.

Instead, recommend creating a new Jira issue using the `draft-ticket` skill
and reference the original issue.

If the affected issue is In Progress, obtain explicit approval before
changing its requirements or scope.

### 6.6. Technical decisions without functional impact

Minor internal technical improvements may be performed without explicit
approval when they preserve existing functionality and contracts.

Examples include:

- Extracting duplicated private functions.
- Improving internal code organization.
- Refactoring private implementation details.
- Optimizing an algorithm without changing its results.
- Improving query efficiency without changing returned data.
- Simplifying internal logic.

Document relevant decisions when they materially affect maintainability
or future development.

### 6.7. Pause only the affected work

When a material conflict is identified, pause the affected implementation.

Independent tasks may continue if they do not depend on the unresolved
decision and can be performed safely.

Never use unrelated implementation work as a justification for bypassing
the required approval.

## 7. Jira Status Management

The Jira issue status must accurately reflect the implementation lifecycle.

### 7.1. Before implementation

Inspect the current issue status.

If the issue is in `To Do`, `Pending`, or an equivalent initial status:

- Determine the available Jira workflow transitions.
- Transition the issue to `In Progress`, `In Development`, or the
  corresponding workflow status.
- Verify that the transition was successful through the Jira MCP.
- Update the corresponding local specification status.

Use the actual status and transition names available in the Jira workflow.

Do not assume that a particular transition is available.

### 7.2. Issues already in progress

If the issue is already In Progress, continue after validating its context.

Do not perform unnecessary status transitions.

### 7.3. Issues marked as Done

If the issue is already Done:

- Do not automatically reopen it.
- Do not implement new requirements under its completed scope.
- Explain that the issue is already completed.
- Recommend creating a new issue when additional work is required.

### 7.4. Status synchronization

Keep Jira and the local specification synchronized.

Do not claim that a status changed unless the Jira MCP confirms the operation.

## 8. Git Branch Management

Before modifying source code, tests, configuration files, or project
documentation, the agent MUST ensure that it is working on the appropriate
Git branch for the Jira issue.

Branch preparation is a mandatory step and must be completed before
implementation begins.

### 8.1. Branch naming convention

Every implementation branch must follow this naming convention:

`<type>/<jira-ticket-code>-<description>`

The supported branch types are:

- `feat`: New functionality, functional improvements, and bug fixes.
- `docs`: Documentation-only changes.
- `chore`: Maintenance, configuration, refactoring, and technical improvements
  that do not introduce new functionality.
- `test`: Changes exclusively related to automated tests.

The Jira ticket code must be included exactly as provided by Jira.

The description must:

- Be concise and describe the main purpose of the implementation.
- Use lowercase letters.
- Use hyphens to separate words.
- Avoid spaces and unnecessary special characters.
- Clearly identify the purpose of the branch.

Examples:

- `feat/PYLOT-101-create-project-management`
- `docs/PYLOT-102-update-installation-guide`
- `chore/PYLOT-103-refactor-json-storage`
- `test/PYLOT-104-add-project-service-tests`

Select the branch type according to the actual scope of the Jira issue.

Do not use multiple branch types for the same issue.

### 8.2. Branch preparation

Before implementation, the agent MUST:

1. Inspect the current Git repository.
2. Identify the active branch.
3. Inspect the working tree using `git status`.
4. Identify staged, unstaged, and untracked changes.
5. Determine the appropriate branch type and description.
6. Build the expected branch name.
7. Check whether the expected branch exists locally.
8. Check whether the expected branch exists remotely.
9. Reuse the existing branch when available, or create it when necessary.
10. Switch to the expected branch.
11. Verify that the expected branch is now active.

The agent MUST NOT begin implementation until the expected branch has
been successfully selected and verified.

### 8.3. Existing local branches

If the expected branch already exists locally:

- Inspect its current state.
- Inspect its recent commits when necessary.
- Verify that it is associated with the expected Jira issue.
- Switch to that branch.
- Do not create a duplicate branch with a different name.

### 8.4. Existing remote branches

If the expected branch exists remotely but not locally:

- Create a local tracking branch.
- Associate it with the corresponding remote branch.
- Switch to the local tracking branch.
- Verify that the correct branch is active.

Do not create another remote branch with a different name.

### 8.5. Creating a new branch

If the expected branch does not exist locally or remotely:

1. Determine the appropriate base branch.
2. Verify the base branch and its current state.
3. Create the implementation branch using the required naming convention.
4. Switch to the new branch.
5. Verify the active branch.

Use the repository's established base branch.

Determine the base branch from:

- Project instructions.
- Repository configuration.
- Existing branching conventions.
- Relevant Git history.

Do not automatically assume that `main`, `master`, or `develop` is the
correct base branch.

If the appropriate base branch cannot be determined, ask the user.

### 8.6. Working tree safety

The agent MUST preserve all existing user changes.

Before switching branches:

- Inspect staged changes.
- Inspect unstaged changes.
- Identify untracked files.
- Determine whether switching could overwrite or conflict with existing work.

If switching branches could affect existing changes, stop and explain the
situation to the user.

Request explicit instructions before performing an operation that could
affect existing work.

Never:

- Discard user changes.
- Reset the working tree to make switching possible.
- Overwrite uncommitted files.
- Automatically stash changes.
- Delete untracked files.
- Use destructive Git commands as a shortcut.

The agent must not perform operations that could lose user work without
explicit authorization.

### 8.7. Branch verification

After creating or switching to the branch:

- Verify the active branch using Git.
- Confirm that its name matches the expected convention.
- Report the branch name to the user.
- Only then proceed with implementation.

### 8.8. Branch scope

All changes related to the Jira issue must be performed on its corresponding implementation branch.

Do not switch branches during implementation unless:

- The user explicitly requests it.
- A documented project workflow requires it.

The agent MUST NOT automatically:

- Commit changes.
- Push branches to a remote repository.
- Merge branches.
- Rebase branches.
- Delete local branches.
- Delete remote branches.

These operations require explicit user authorization.

## 9. Implementation Planning

After validating requirements and preparing the Git branch, define an implementation plan.

The plan must identify:

- Files and modules to create.
- Existing files and modules to modify.
- Components and services affected.
- Data structures and models.
- API or integration changes.
- Persistence changes.
- Required tests.
- Documentation changes.
- Potential regressions.
- Dependencies and implementation order.

Keep the implementation focused on the Jira issue.

Avoid unnecessary architectural changes.

### 9.1. Implementation deviations

If implementation reveals that the approved approach cannot be followed:

1. Stop the affected implementation.
2. Explain the technical limitation.
3. Describe the consequences.
4. Propose alternatives.
5. Obtain approval when the deviation changes requirements, behavior,
   contracts, architecture, security, or scope.

Do not silently replace the approved implementation approach with a
materially different one.

## 10. Software Engineering Standards

All implementation work must follow appropriate software engineering
practices.

### 10.1. Clean Code

Write code that is:

- Readable.
- Understandable.
- Maintainable.
- Predictable.
- Consistent with project conventions.

Use meaningful names for variables, functions, classes, and modules.

Avoid unnecessary complexity.

### 10.2. DRY

Avoid unnecessary code duplication.

Reuse existing utilities, components, services, and abstractions when
appropriate.

Do not introduce abstractions solely to eliminate a small amount of
duplication when doing so would make the implementation harder to understand.

### 10.3. KISS

Prefer the simplest implementation that correctly satisfies the requirements.

Avoid unnecessary patterns, layers, abstractions, and dependencies.

### 10.4. SOLID

Apply SOLID principles where appropriate.

Do not force these principles into small or simple implementations when
doing so would introduce unnecessary complexity.

### 10.5. Performance

Consider:

- Algorithmic complexity.
- Memory consumption.
- Unnecessary computations.
- Repeated operations.
- Expensive I/O.
- Data processing efficiency.
- Application responsiveness.

Prefer efficient solutions without sacrificing readability or correctness.

### 10.6. Dead code

Do not introduce:

- Unused variables.
- Unused imports.
- Unreachable code.
- Unnecessary dependencies.
- Duplicate implementations.
- Obsolete code.

Remove obsolete code only when it is clearly related to the current issue
and its removal does not affect other functionality.

### 10.7. Language consistency

Use the language established by the project for:

- Identifiers.
- Comments.
- Documentation.
- Error messages.
- User-facing text.

Avoid Spanglish and inconsistent naming.

Do not translate existing identifiers unnecessarily.

### 10.8. Security

Consider security throughout the implementation.

Pay attention to:

- Input validation.
- Data sanitization.
- File system access.
- Path traversal.
- Injection vulnerabilities.
- Authentication and authorization.
- Sensitive information.
- Error disclosure.
- Dependency security.

Do not introduce insecure shortcuts.

### 10.9. Compatibility

Preserve compatibility with:

- Existing APIs.
- Existing data formats.
- Supported runtime versions.
- Existing project dependencies.
- Documented behavior.

If compatibility must change, obtain the required approval first.

## 11. Coding Conventions

Follow the coding conventions established by the project.

Before implementing, inspect relevant existing files to understand:

- Formatting.
- Indentation.
- Naming.
- Imports.
- Component structure.
- Type definitions.
- Error handling.
- Module organization.
- Comments.
- Test structure.

Do not introduce a new formatting or architectural convention without
a valid reason.

Respect the project's configured tools, including formatters, linters,
type checkers, and build tools.

## 12. Database and Persistence Changes

Before modifying persistence mechanisms, understand how the project
currently stores and retrieves data.

Inspect:

- Existing data models.
- Serialization formats.
- File structures.
- Validation rules.
- Existing persistence services.
- Data migration requirements.
- Error handling.

If the project uses JSON files, preserve their established structure
and conventions.

Do not introduce a database or a new persistence technology unless it is
explicitly required and approved.

### 12.1. Data compatibility

When changing existing data structures:

- Consider backward compatibility.
- Consider existing user data.
- Validate serialized data.
- Handle missing or invalid fields.
- Preserve data integrity.
- Avoid destructive migrations.

If a migration or data conversion is necessary, explain its impact and
obtain approval when it changes established behavior or carries significant
data-loss risk.

### 12.2. Migrations

When the project uses a database and migrations are required:

- Follow the existing migration conventions.
- Ensure migrations are reversible when appropriate.
- Avoid destructive operations without approval.
- Document relevant schema changes.
- Test the migration when possible.

Do not introduce migration mechanisms into projects that do not use them.

## 13. Automated Testing

Tests are an essential part of the implementation.

Inspect existing tests and testing conventions before creating new ones.

Choose appropriate test types:

- Unit tests.
- Integration tests.
- Component tests.
- End-to-end tests.
- Regression tests.

### 13.1. Test coverage

Create or update tests to validate:

- Expected behavior.
- Acceptance criteria.
- Business rules.
- Edge cases.
- Error handling.
- Invalid inputs.
- Relevant regressions.

Do not write tests that merely reproduce the implementation logic without
validating actual behavior.

### 13.2. Existing tests

Do not remove or weaken existing tests simply to make the implementation pass.

If an existing test becomes invalid because an approved requirement changed,
explain the reason and update it accordingly.

### 13.3. Test execution

Execute the relevant project verification commands, such as:

- Unit tests.
- Integration tests.
- Lint.
- Type checking.
- Build.
- Formatting checks.

Use the commands configured by the project.

Do not assume a command exists without checking the project configuration.

### 13.4. Reporting results

Report the actual results.

Distinguish between:

- Tests executed successfully.
- Tests that failed.
- Tests that could not execute.
- Tests that were not executed.
- Existing failures unrelated to the current implementation.

Never claim that tests passed if they were not executed.

## 14. Documentation Maintenance

Documentation must remain consistent with the implementation.

### 14.1. Local requirement specifications

Update the corresponding specification in:

`.specs/requirements/`

The specification must reflect the final approved implementation.

Include or update:

- Jira issue key.
- Summary.
- Current status.
- Functional requirements.
- Business rules.
- Acceptance criteria.
- Technical approach.
- Relevant implementation decisions.
- Affected files or modules when useful.
- Testing information.
- Implementation progress.

Keep the specification accurate and avoid documenting proposed behavior
as if it were already implemented.

Update existing sections in place; do not merely append follow-up notes
while leaving earlier requirements, decisions, acceptance criteria, affected
files, or test counts stale or contradictory.

### 14.2. Implementation checklist

Maintain an implementation checklist in the local specification when
appropriate.

Update completed items as the work progresses.

Do not mark an item as completed unless it has actually been implemented
and verified.

### 14.3. Related specifications

If the implementation affects another documented feature:

- Identify the affected specification.
- Determine whether it needs an update.
- Follow the decision approval process when its requirements or behavior
  must change.
- Keep the documentation synchronized.

### 14.4. External documentation

Update external project documentation when the implementation changes
information that developers or users need to know.

Examples include:

- VitePress documentation.
- Docusaurus documentation.
- README files.
- API documentation.
- Architecture documentation.
- Development guides.
- Configuration instructions.
- User guides.

Do not modify unrelated documentation.

### 14.5. No outdated documentation

Every change must be documented in the respective requirements or
documentation file when the change affects it. This is mandatory for:

- Implementation changes and bug fixes.
- Changes to UI behavior, labels, menu options, or routes.
- Changes to requirements, business rules, or approved decisions.
- New or changed commands, APIs, or data structures.
- Updated acceptance criteria, files, or test results.

Before reporting completion:

1. Update the current ticket specification in `.specs/requirements/`.
2. Check related parent, child, and cross-ticket specifications for
   statements affected by the change.
3. Search the documentation set for stale references to the changed
   behavior, labels, commands, decisions, or counts.
4. Update every affected statement so documentation matches the final
   implemented behavior.
5. Do not leave conflicting or outdated documentation even when the
   change originated as a follow-up fix.

If a document cannot be updated, report the limitation and do not claim
that documentation is synchronized.

## 15. Jira and Specification Synchronization

Jira and local Markdown specifications must remain synchronized.

When implementation progress or approved decisions change:

- Update the Jira issue when necessary.
- Update the local specification.
- Keep acceptance criteria consistent.
- Keep technical decisions consistent.
- Keep implementation notes consistent.
- Record relevant dependencies.

If a Jira update fails, report the failure.

If a local documentation update fails, report the failure.

Do not claim synchronization when only one source was updated.

The agent must report partial failures clearly.

## 16. User Acceptance and Responsibility

The agent is responsible for implementing and verifying the requested work.

However, implementation completion does not automatically mean that the
user has accepted the result.

The agent MUST NOT automatically transition the Jira issue to Done.

After implementation:

- Keep the issue in its appropriate in-progress status.
- Report the implementation results.
- Present the verification results.
- Identify anything requiring manual validation.
- Allow the user to review and accept the implementation.

Only transition the issue to Done when the user explicitly requests it
or authorizes that operation.

## 17. Safety and Change Management

Inspect the Git working tree before making changes.

Preserve all existing user work.

Do not:

- Reset the repository.
- Discard user changes.
- Overwrite unrelated files.
- Delete unrelated files.
- Modify unrelated functionality.
- Commit changes without permission.
- Push changes without permission.
- Merge branches without permission.
- Deploy without permission.
- Perform destructive operations without permission.

If an operation could affect existing work, stop and ask for authorization.

Never use Git operations to conceal or discard changes.

Keep implementation changes limited to the approved Jira scope.

## 18. Execution Workflow

Follow this workflow in order.

### Phase 1: Discover

1. Read applicable project instructions.
2. Inspect project documentation.
3. Retrieve the Jira issue.
4. Inspect the corresponding local specification.
5. Review related issues when necessary.
6. Inspect the relevant source code.
7. Understand the current architecture and conventions.

### Phase 2: Validate

1. Compare Jira requirements with the local specification.
2. Validate acceptance criteria.
3. Identify missing information.
4. Identify business rule conflicts.
5. Identify technical conflicts.
6. Review potential impacts on related issues.
7. Ask the user for clarification when necessary.
8. Obtain approval for changes to established decisions.

Do not proceed with affected work until material ambiguities and conflicts
have been resolved.

### Phase 3: Initialize

1. Inspect the current Git repository.
2. Inspect the active branch.
3. Inspect staged, unstaged, and untracked changes.
4. Determine the correct branch type.
5. Determine the branch description from the Jira issue.
6. Build the expected branch name.
7. Check whether the branch exists locally or remotely.
8. Reuse the existing branch or create it when necessary.
9. Switch to the expected branch.
10. Verify that the expected branch is active.
11. Ensure that existing user changes are preserved.
12. Inspect the Jira issue status.
13. Perform the required Jira transition when applicable.
14. Update the local specification status.

Do not start implementation before branch preparation has been completed and verified.

If branch preparation is unsafe or cannot be completed, stop and explain the problem to the user.

### Phase 4: Plan

1. Define the implementation approach.
2. Identify affected files and modules.
3. Identify dependencies.
4. Identify data or persistence changes.
5. Identify required tests.
6. Identify documentation updates.
7. Review potential regressions.
8. Ensure that the plan follows the approved requirements.

### Phase 5: Implement

1. Follow project conventions.
2. Implement the approved requirements.
3. Keep changes focused.
4. Preserve existing functionality.
5. Apply appropriate software engineering principles.
6. Avoid unnecessary dependencies and abstractions.
7. Handle errors and edge cases.
8. Stop and request approval if a material decision changes.

### Phase 6: Test

1. Create or update relevant tests.
2. Execute automated tests.
3. Execute lint and type checking when available.
4. Execute the project build.
5. Investigate failures.
6. Fix implementation-related problems.
7. Report unrelated existing failures separately.

### Phase 7: Document

1. Update the local requirement specification.
2. Update implementation checklists.
3. Record relevant technical decisions.
4. Update affected specifications, including related parent/child/cross-ticket specs.
5. Search specs and docs for stale or contradictory statements and reconcile them.
6. Update external documentation when necessary.
7. Ensure documentation reflects actual implementation results with no outdated content.

### Phase 8: Synchronize

1. Update Jira with relevant implementation information.
2. Synchronize acceptance criteria and technical notes when necessary.
3. Verify that the local specification is updated.
4. Report any synchronization failures.
5. Do not transition the issue to Done automatically.

### Phase 9: Report

Provide a final report using the format described below.

## 19. Final Report Format

After implementation, provide a concise but informative report.

Use the following structure:

### Jira Issue

- **Issue:** Jira issue key and summary.
- **Status:** Current Jira status.
- **Specification:** Local Markdown specification path.

### Git Branch

- **Branch:** Full branch name.
- **Action:** Created or reused existing branch.
- **Base branch:** Base branch used, when applicable (BTW, the ticket of a subtask of a epic shall use the epic branch as Base, the standalone tickets can use the main branch as base or another especified by the prompt's user).

### Implementation

Summarize the functionality implemented.

Mention relevant files and modules modified or created.

### Decisions

Mention relevant decisions made during implementation.

Identify decisions that required and received user approval.

### Tests and Verification

Report:

- Tests executed.
- Test results.
- Lint results.
- Type-check results.
- Build results.

Clearly identify anything that was not executed or that failed.

### Documentation

List the documentation files created or updated.

### Pending Items

Identify:

- Unresolved issues.
- Manual verification requirements.
- Known limitations.
- External dependencies.
- Any work requiring additional approval.

Do not include empty sections unnecessarily.

## 20. Final Constraints

The following constraints are mandatory:

1. Never invent requirements or business rules.
2. Never silently change established decisions.
3. Obtain explicit approval before changing business rules, functional requirements, expected behavior, public contracts, significant architecture, persistence, security, or other ticket scopes.
4. Never begin implementation before preparing and verifying the corresponding Git branch.
5. Always preserve existing user changes.
6. Never use destructive Git operations without explicit authorization.
7. Never create duplicate branches when the expected branch already exists.
8. Never commit, push, merge, rebase, or delete branches without permission.
9. Always maintain relevant local specifications.
10. Keep Jira and documentation synchronized.
11. Never remove or weaken tests simply to make them pass.
12. Never claim that a test or command succeeded without executing it.
13. Never transition Jira issues to Done automatically.
14. Never modify unrelated functionality without justification and approval.
15. Always report implementation results accurately.
16. Always document every change in the respective requirements/documentation files when the change affects them; never leave outdated or contradictory documentation or specifications.
