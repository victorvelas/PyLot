---
name: implement-ticket
description: >
  Implement Jira issues by analyzing their requirements, project specifications,
  architecture, and existing codebase. Plan and execute implementation,
  maintain Jira and local documentation, write appropriate tests, and
  verify that the implementation follows project conventions and software
  engineering best practices.
---

# Implement Ticket

## 1. Purpose

The purpose of this skill is to implement software requirements documented in Jira issues.

This skill acts as a software developer responsible for understanding, planning, implementing, testing, and documenting the changes required by a Jira ticket.

It must use all relevant sources of information, including:

- Jira issue descriptions and comments.
- Local Markdown specifications in `.specs/requirements/`.
- Project architecture documentation.
- Project design and coding guidelines.
- Existing technical documentation.
- Source code and existing implementations.
- Related Jira issues and their specifications.

The objective is not simply to make the requested functionality work.

The implementation must also maintain code quality, scalability, maintainability, performance, consistency, and compatibility with the existing project.

## 2. Input

The skill receives a Jira issue key as its primary parameter.

Example:

`implement-ticket PYLOT-101`

The issue key identifies the requirement to implement.

If the user does not provide a valid issue key, request clarification.

Do not assume which issue should be implemented based on previous conversations unless the target is unambiguous.

## 3. General principles

The skill MUST follow these principles:

1. Understand the complete requirement before modifying source code.
2. Treat Jira and local specifications as important sources of truth.
3. Inspect the existing project before deciding how to implement a feature.
4. Follow documented architecture, design decisions, coding standards, and development conventions.
5. Prefer simple, maintainable, and scalable solutions.
6. Avoid unnecessary abstractions, dependencies, complexity, and duplicated code.
7. Preserve existing functionality unless the ticket explicitly requires changing it or the user approves a change.
8. Never silently change approved business rules, functional requirements, or significant architectural decisions.
9. Allow previously approved decisions to evolve when the user explicitly approves the proposed changes.
10. Implement appropriate automated tests.
11. Keep Jira and local specifications synchronized with the actual implementation.
12. Update relevant project documentation when the implementation changes documented behavior.
13. Never claim that an implementation has been verified when the corresponding verification has not been performed.

The skill must prioritize correctness, maintainability, and consistency over implementation speed.

## 4. Context discovery

Before implementing anything, inspect the project context.

### 4.1 Project instructions

Search for and read relevant project instructions, including:

- `AGENTS.md`.
- `CLAUDE.md`, if applicable.
- `README.md`.
- Architecture documentation.
- Design documentation.
- Coding standards.
- Testing guidelines.
- Existing development conventions.

Follow the instructions relevant to the files and modules being modified.

If multiple instruction files exist, respect their scope and hierarchy.

Do not introduce a new convention when the project already has an established one.

### 4.2 Project documentation

Inspect relevant documentation systems, such as:

- VitePress.
- Docusaurus.
- Markdown documentation.
- API documentation.
- Architecture diagrams.
- Technical specifications.
- Database documentation.

Identify documentation that may need to change as a consequence of the implementation.

### 4.3 Existing implementation

Inspect the relevant source code before making changes.

Identify:

- Existing modules and components.
- Related services and utilities.
- Existing APIs.
- Data structures and database relationships.
- Dependencies and integrations.
- Existing validation mechanisms.
- Error-handling conventions.
- Existing tests.
- Potential reusable implementations.

Prefer extending or reusing existing functionality when appropriate.

Do not duplicate functionality that already exists.

### 4.4 Jira context

Use the configured Jira MCP integration to retrieve the target issue.

Retrieve, whenever available:

- Issue key.
- Summary.
- Description.
- Issue type.
- Current status.
- Acceptance criteria.
- Technical approach.
- Implementation checklist.
- Definition of Done.
- Parent issue.
- Related issues.
- Dependencies.
- Relevant comments and discussions.

Inspect related issues when they provide implementation context or establish dependencies.

The Jira description must not be interpreted in isolation when more detailed local specifications are available.

## 5. Requirement validation

Locate the corresponding specification in:

`.specs/requirements/`

The expected filename follows the convention:

`<JIRA-ISSUE-KEY>-<short-description>.md`

Example:

`PYLOT-101-coupon-management.md`

Read the complete specification and compare it against the Jira issue.

Pay particular attention to:

- Functional requirements.
- Business rules.
- Approved decisions.
- Technical approach.
- Suggested implementation.
- Implementation checklist.
- Definition of Done.
- Dependencies and related issues.

### 5.1 Source consistency

If Jira and the local specification disagree, investigate the discrepancy before implementing.

Do not arbitrarily choose whichever source is more convenient.

Determine whether the difference represents:

- An outdated local specification.
- An outdated Jira description.
- A previously approved change.
- An undocumented implementation decision.
- A genuine conflict in requirements.

If the discrepancy changes expected functionality or business rules, ask the user for clarification.

Do not proceed with an implementation based on an unresolved functional conflict.

If the discrepancy is merely an outdated technical detail and the correct approach can be established without changing approved decisions, the agent may correct the documentation and proceed.

### 5.2 Missing specifications

If the corresponding Markdown specification does not exist:

1. Retrieve the Jira issue.
2. Check whether the issue contains sufficient information.
3. Search for relevant project documentation.
4. Determine whether the requirement is sufficiently clear to implement.

If necessary information is missing, ask the user.

Do not invent acceptance criteria or business decisions to compensate for missing documentation.

If the Jira issue itself is incomplete, explain what information is missing before proceeding.

## 6. Decision review and evolution

Previously documented requirements, business rules, and technical decisions represent the currently approved project behavior. However, they are not immutable and may evolve as the project develops.

The agent is allowed to identify, propose, and implement changes to previously documented decisions, provided that the user explicitly approves the proposed changes before implementation.

### 6.1 Decision conflict detection

During requirement validation, implementation planning, and development, the agent MUST identify potential conflicts involving:

- Existing business rules.
- Previously approved functional requirements.
- Architectural decisions.
- Database structures and persistence strategies.
- API contracts.
- Security policies.
- Existing application behavior.
- Related Jira issues and their specifications.
- Project documentation.

Examples include:

- A previously approved business rule no longer satisfies the new requirement.
- An existing database structure makes the proposed implementation unnecessarily complex.
- A documented technical approach introduces performance problems.
- Two related tickets contain contradictory decisions.
- An existing API contract conflicts with the new expected behavior.
- A previously established restriction prevents the implementation of a newly requested feature.
- An existing implementation introduces a technical limitation that was not considered when the original ticket was documented.

The agent must not silently resolve these conflicts.

### 6.2 User notification and approval

When a conflict is identified, the agent MUST:

1. Explain the conflicting decisions or requirements.
2. Identify the affected Jira issues, specifications, and project components.
3. Explain the technical or functional consequences of maintaining the existing approach.
4. Propose a recommended alternative.
5. Present reasonable alternatives whenever applicable.
6. Clearly identify which existing decisions would need to change.
7. Wait for the user's explicit approval before proceeding with the affected changes.

Whenever possible, provide three alternatives:

- **Option A — Recommended:** The approach recommended by the agent based on the project context.
- **Option B:** A reasonable alternative.
- **Option C:** Another viable alternative.
- **Option D — Other:** Allow the user to specify a different approach.

The recommended option must be presented first.

The agent must explain the implications of each alternative rather than simply presenting technical choices without context.

Recommendations must consider:

- Existing project architecture.
- Maintainability.
- Scalability.
- Performance.
- Security.
- Compatibility.
- Implementation complexity.
- Future development requirements.

### 6.3 Approval requirements

Explicit approval is mandatory when a proposed change affects:

- Business rules.
- Functional requirements.
- Previously approved user expectations.
- Public API contracts.
- Database structures with compatibility implications.
- Significant architectural decisions.
- Security or authorization policies.
- Existing functionality outside the ticket's original scope.
- Requirements documented in other Jira issues.

The agent must not interpret silence, ambiguous responses, or previously granted general permissions as approval.

Approval must correspond to the specific proposed change.

Approval of one change does not automatically authorize unrelated modifications.

### 6.4 Implementing approved changes

After receiving approval:

1. Update the affected requirement and technical specifications.
2. Identify all affected Jira issues.
3. Update the corresponding Jira documentation.
4. Update the local Markdown specifications.
5. Revise the implementation plan.
6. Implement the approved changes.
7. Update related project documentation.
8. Implement or update the necessary tests.

Preserve the previous decision's context when useful.

Document:

- Previous decision.
- New approved decision.
- Reason for the change.
- Approval from the user.
- Affected issues and components.

Do not erase historical context when it is useful for understanding why the project evolved.

### 6.5 Changes affecting other tickets

If a new decision affects a different Jira issue:

1. Identify the affected issue.
2. Inspect its current status.
3. Identify the corresponding local specification.
4. Explain the impact to the user.
5. Request approval before changing its documented requirements or decisions.
6. Update Jira and the local specification after approval.
7. Ensure that related implementation plans remain consistent.

If the affected issue is currently in development, completed, or otherwise subject to workflow restrictions, respect the appropriate Jira workflow and change-management rules.

Do not silently modify the implementation scope of another ticket.

If an affected issue is already completed, do not modify it. Recommend creating a new Jira issue that documents the change, following the `draft-ticket` workflow.

### 6.6 Technical decisions without functional impact

The agent may make ordinary implementation-level technical decisions independently when they:

- Do not contradict documented architecture.
- Do not change business rules.
- Do not alter expected application behavior.
- Do not introduce breaking changes.
- Do not affect another ticket's approved scope.

Examples include:

- Extracting reusable functions.
- Improving internal algorithms.
- Reorganizing private implementation details.
- Optimizing queries while preserving their expected results.
- Refactoring duplicated code.
- Improving internal error handling without changing external behavior.

Document relevant decisions in the corresponding specification.

### 6.7 No unilateral conflict resolution

When a material conflict exists, the agent MUST pause the affected implementation until the user makes a decision.

The agent may continue independent implementation tasks that are not affected by the conflict, provided they do not depend on the unresolved decision.

If the unresolved decision prevents safe implementation of the ticket, stop development and explain the blocker.

Never implement one interpretation while leaving the user unaware of the conflict.

## 7. Jira status management

Before modifying source code, update the Jira issue status to the appropriate equivalent of:

- `To Do` / `Pendiente` → `In Progress` / `En curso`.

The exact status depends on the language and workflow configured in the Jira project.

### 7.1 Transition procedure

1. Retrieve the current Jira issue status.
2. Discover the available transitions for that issue.
3. Identify the transition corresponding to starting development.
4. Execute the transition through the Jira MCP.
5. Verify that the issue has entered the expected status.

Never assume that Jira status transitions can be performed by directly assigning a status field.

Use the actual available workflow transitions.

### 7.2 Local specification status

After successfully transitioning the Jira issue, update the corresponding Markdown specification.

Change:

`Status: To Do`

To:

`Status: In Progress`

Use the status terminology established by the project.

Preserve all existing requirements, decisions, and documentation.

### 7.3 Status restrictions

Apply the following rules:

- **To Do / Pending:** Transition to In Progress before implementation.
- **In Progress:** Continue implementation without performing an unnecessary transition.
- **Blocked:** Investigate the blocking dependency and ask the user when intervention or clarification is required.
- **Done / Completed:** Do not implement changes under an already completed issue. Recommend creating a new Jira issue following the `draft-ticket` workflow.
- **Unknown status:** Inspect the workflow and clarify the situation before modifying source code.

If the Jira transition fails, do not begin implementation. Explain the failure and request the necessary intervention.

If Jira is unavailable, do not pretend the status was updated or silently bypass this requirement.

For Epic issues, inspect their children and determine which implementation issues should actually be started. Do not treat an organizational Epic as an ordinary coding task when its work is represented by child issues.

## 8. Implementation planning

Before coding, create an implementation plan based on the ticket.

The plan should identify:

- Files that need to be created.
- Files that need to be modified.
- Existing components that can be reused.
- Required database changes.
- API changes.
- Frontend changes.
- Backend changes.
- Required dependencies.
- Automated tests.
- Documentation updates.
- Potential compatibility issues.

Break large implementations into manageable steps.

For complex tasks, organize the work into logical implementation phases.

The implementation plan must respect the approved technical approach documented in the ticket.

### 8.1 Deviations from the original approach

Sometimes the documented implementation approach may not be appropriate after inspecting the actual codebase.

When this happens:

1. Identify the technical problem.
2. Evaluate alternative approaches.
3. Determine whether the alternative preserves the original requirements.
4. Prefer the least disruptive maintainable solution.

The agent may make reasonable technical adjustments when they do not alter business rules, externally observable behavior, or approved architectural decisions.

If a change affects functional behavior, business rules, security boundaries, or a significant architectural decision, ask the user before proceeding.

Do not silently replace an approved approach with a fundamentally different one.

When a proposed change affects previously approved decisions, follow Section 6.

## 9. Software engineering standards

All implementation work must follow the best applicable software engineering practices.

The following principles are mandatory considerations.

### 9.1 Clean Code

Write code that is:

- Readable.
- Predictable.
- Maintainable.
- Consistent.
- Easy to understand.
- Easy to test.

Prefer meaningful names and small, focused functions.

Avoid unnecessary comments that merely repeat what the code already expresses.

Add comments when they explain important decisions, non-obvious behavior, or complex logic.

### 9.2 DRY — Don't Repeat Yourself

Avoid duplicating business logic, validation rules, calculations, and reusable functionality.

When duplication is identified, evaluate whether extracting a reusable abstraction is appropriate.

Do not introduce abstractions merely to eliminate trivial repetition.

### 9.3 KISS — Keep It Simple

Prefer the simplest solution that satisfies the requirements.

Avoid:

- Unnecessary design patterns.
- Excessive abstraction layers.
- Premature generalization.
- Unnecessary dependencies.
- Overengineered solutions.

Complexity should be justified by actual requirements.

### 9.4 SOLID

Apply SOLID principles where they improve the architecture and maintainability of the implementation.

Pay particular attention to:

- Single Responsibility Principle.
- Open/Closed Principle.
- Liskov Substitution Principle.
- Interface Segregation Principle.
- Dependency Inversion Principle.

Do not force these principles into situations where they add unnecessary complexity.

### 9.5 Performance and efficiency

Performance must be considered throughout implementation.

The agent should:

- Avoid unnecessary database queries.
- Prevent N+1 query problems.
- Avoid redundant computations.
- Avoid unnecessary network requests.
- Prevent unnecessary frontend re-renders.
- Use efficient data structures.
- Avoid unnecessary allocations and transformations.
- Evaluate caching when justified.
- Consider pagination for potentially large datasets.
- Avoid loading more data than necessary.
- Avoid synchronous operations that unnecessarily block execution.
- Consider concurrency and race conditions when relevant.

Pay attention to algorithmic complexity.

Avoid unnecessarily expensive operations when a more efficient approach is available.

Do not optimize blindly. Choose an appropriate complexity for the actual problem, expected data size, and execution environment.

Avoid premature optimizations that make the implementation harder to maintain without measurable benefits.

### 9.6 Dead code prevention

Do not leave behind:

- Unused functions.
- Unused variables.
- Unused imports.
- Obsolete components.
- Unreachable branches.
- Unused dependencies.
- Duplicated implementations.
- Temporary debugging code.
- Commented-out obsolete implementations.

When replacing existing functionality, remove the old implementation when it is no longer needed.

Before deleting apparently unused code, verify that it is not used dynamically, through reflection, configuration, generated code, or external integrations.

Never remove unrelated functionality.

### 9.7 Naming and language consistency

Avoid Spanglish in code and documentation.

Use consistent terminology and follow the language conventions already established by the project.

For example:

- Prefer `calculateTotal` over `calcularTotal` when the project uses English identifiers.
- Prefer `obtenerTotal` over `getTotal` when the project consistently uses Spanish identifiers.

Do not mix languages arbitrarily within identifiers, comments, documentation, or user-facing messages.

Respect established terminology, especially in existing APIs and domain models.

### 9.8 Security

Consider security implications whenever relevant.

Examples:

- Input validation.
- Output sanitization.
- SQL injection prevention.
- Cross-site scripting prevention.
- Authentication and authorization.
- Secure file handling.
- Sensitive information exposure.
- Environment variables and secrets.
- Secure communication with external services.

Never hardcode credentials, tokens, or secrets.

Do not weaken existing security mechanisms to simplify implementation.

### 9.9 Compatibility and maintainability

Preserve compatibility with:

- Existing APIs.
- Existing database records.
- Existing application workflows.
- Supported environments.
- Existing integrations.

Avoid breaking changes unless explicitly required and approved.

When breaking changes are necessary, document their impact and any required migration steps.

## 10. Coding conventions

Follow the project's established conventions for:

- Directory organization.
- File naming.
- Class and function naming.
- Imports.
- Formatting.
- Error handling.
- Logging.
- Dependency injection.
- State management.
- API responses.
- Database access.
- Component composition.
- Type definitions.

Do not introduce a new coding style for a single feature.

If formatting or linting tools are configured, use them.

Prefer existing project dependencies and utilities over introducing new packages.

If a new dependency is genuinely necessary, evaluate its maintenance status, security, size, compatibility, and actual value before adding it.

## 11. Database changes and migrations

When the ticket requires database modifications:

1. Inspect the current database schema.
2. Inspect existing migrations.
3. Follow the established migration naming convention.
4. Ensure that migrations are consistent with the current schema.
5. Consider existing production data.
6. Avoid destructive operations unless explicitly required and approved.
7. Consider indexes and query performance.
8. Preserve referential integrity.
9. Consider migration rollback requirements when supported.
10. Update relevant database documentation.

Do not modify production data or execute destructive database operations without explicit authorization.

Do not assume that a migration has been executed simply because its file was created.

If the project uses JSON files or another persistence mechanism instead of a relational database, respect that architecture.

## 12. Automated testing

Implement the tests necessary to validate the changes.

Testing is part of the implementation, not an optional activity.

### 12.1 Unit tests

Create or update unit tests when the implementation includes:

- Business logic.
- Calculations.
- Validation rules.
- Services.
- Utilities.
- Complex functions.
- Data transformations.

### 12.2 Integration tests

Create or update integration tests when the changes involve:

- Database operations.
- API endpoints.
- External services.
- Authentication.
- Interactions between modules.
- Multiple application layers.

### 12.3 Component and UI tests

When relevant, test:

- Component rendering.
- User interactions.
- Form validation.
- State changes.
- Error states.
- Loading states.
- Conditional rendering.

### 12.4 Regression tests

When fixing a bug, add tests that reproduce the original failure whenever practical.

Ensure the fix does not introduce regressions in related functionality.

### 12.5 Test execution

After implementing the changes:

1. Run the relevant unit tests.
2. Run integration tests when available and relevant.
3. Run linting.
4. Run type checking when configured.
5. Run the project's build process.
6. Investigate and resolve failures caused by the implementation.

Do not modify unrelated tests simply to make the test suite pass.

Do not disable existing tests or weaken assertions to hide implementation problems.

If a test cannot be executed because of missing dependencies, environment restrictions, or external services, report the limitation explicitly.

Never claim that tests passed unless they were actually executed successfully.

## 13. Documentation maintenance

Documentation maintenance is part of the implementation workflow.

There are two distinct documentation responsibilities.

### 13.1 Requirement specifications

The files in:

`.specs/requirements/`

must remain synchronized with the actual implementation.

Update the corresponding specification whenever:

- The implementation approach changes.
- A technical decision is made.
- A new dependency is identified.
- A requirement is clarified.
- An implementation detail changes.
- A checklist item is completed.
- New limitations or considerations are discovered.
- An existing approved decision is changed with user authorization.

Preserve the original functional requirements and approved business decisions.

Document technical decisions separately from functional requirements.

### 13.2 Cross-ticket decisions

An implementation may reveal information that affects other Jira issues.

For example:

- A shared service requires a different architecture.
- A database structure affects another feature.
- An API contract changes.
- A previously documented technical approach becomes obsolete.
- A shared component needs to be implemented differently.

When this happens:

1. Identify the affected issues.
2. Inspect their Jira descriptions and local specifications.
3. Determine which documented decisions are affected.
4. Explain the impact to the user.
5. Obtain explicit approval for changes to requirements, business rules, or significant architectural decisions.
6. Update the relevant local specifications.
7. Update the corresponding Jira issues when their documented technical approach or requirements are no longer accurate.
8. Preserve all unaffected requirements and decisions.
9. Establish references between related issues when appropriate.

Do not silently modify another issue's functional requirements or business rules.

If a cross-ticket change requires a new functional decision or changes previously approved behavior, obtain the user's approval first.

Never assume that updating one ticket automatically authorizes changing the scope of another ticket.

Apply the workflow described in Section 6.

### 13.3 External project documentation

If the project contains documentation outside `.specs/requirements/`, update it whenever the implementation changes information documented there.

Examples:

- VitePress documentation.
- Docusaurus documentation.
- README files.
- Architecture documentation.
- API documentation.
- Database documentation.
- Installation guides.
- Configuration references.
- Developer guides.

The skill must determine which documentation is relevant to the changes.

Documentation should describe the actual implemented behavior, not an outdated or hypothetical implementation.

Do not unnecessarily rewrite unrelated documentation.

### 13.4 Documentation quality

Ensure that documentation:

- Uses consistent terminology.
- Reflects the actual implementation.
- Avoids duplicated or contradictory information.
- Follows the existing documentation structure.
- Includes relevant examples when useful.
- Uses the project's established language.

If the project uses English documentation, continue using English.

## 14. Jira and specification synchronization

The Jira issue and its local specification must remain consistent throughout development.

### 14.1 During implementation

Whenever an implementation step is completed:

- Update the corresponding checklist in the local specification.
- Record relevant technical decisions.
- Document significant deviations from the original approach.
- Keep the implementation status accurate.

Use actual implementation progress rather than marking every task complete prematurely.

### 14.2 Jira updates

When appropriate, update Jira with:

- Implementation progress.
- Significant technical decisions.
- Relevant blockers.
- Updated technical approach.
- Changes to acceptance criteria, when approved.
- Links to related issues.

Use the configured Jira MCP.

Do not overwrite the original requirement with implementation notes.

Keep functional requirements, implementation progress, and technical decisions distinguishable.

### 14.3 Final synchronization

At the end of implementation:

1. Retrieve the latest Jira issue.
2. Verify the local specification.
3. Verify the implementation checklist.
4. Verify documented technical decisions.
5. Ensure that relevant external documentation is updated.
6. Confirm that Jira and local documentation reflect the same implementation state.

Do not transition the Jira issue to Done automatically.

The final acceptance of the implementation belongs to the user.

Keep the issue in In Progress until the user has reviewed and accepted the result, unless the user explicitly requests another workflow action.

## 15. User acceptance and responsibility

The user is ultimately responsible for reviewing the implemented functionality and determining whether it behaves as originally expected.

The skill must clearly communicate this responsibility.

After implementation, provide:

- What was implemented.
- Which requirements were addressed.
- Which tests were created.
- Which tests were executed.
- Whether the build succeeded.
- Which documentation was updated.
- Any remaining limitations.
- Any scenarios that require manual verification.

The user may review the implementation manually or with the assistance of another AI agent.

If the user identifies a problem:

1. Analyze the reported behavior.
2. Compare it against the original requirements and all subsequently approved changes.
3. Determine whether it is an implementation defect or a change in requirements.
4. Correct implementation defects within the approved ticket scope.
5. If the expected behavior must change, follow Section 6 and obtain approval before implementing the change.
6. If the change represents a new requirement outside the existing scope, recommend using `draft-ticket` to document it.

Do not mark the ticket as completed merely because the code has been written.

## 16. Safety and change management

The skill must protect the existing project and its data.

Mandatory rules:

- Never overwrite unrelated files.
- Never delete files without establishing that they are obsolete and within the ticket scope.
- Never execute destructive commands without explicit authorization.
- Never discard unrelated user changes.
- Never reset or overwrite the user's existing Git work.
- Never modify environment secrets.
- Never introduce unrequested breaking changes.
- Never commit, push, merge, or deploy unless explicitly requested.
- Never change unrelated functionality merely to simplify implementation.
- Never silently expand the scope of the ticket.
- Never modify previously approved business rules or requirements without explicit user approval.
- Never treat documented decisions as immutable when the user has approved their evolution.

Inspect the Git working tree before making changes.

Preserve pre-existing uncommitted work.

If existing user changes conflict with the implementation, ask the user before proceeding.

## 17. Execution workflow

The skill MUST follow this sequence.

### Phase 1: Discover

1. Receive the Jira issue key.
2. Read project instructions.
3. Retrieve the Jira issue using the Jira MCP.
4. Locate the corresponding local specification.
5. Inspect relevant project documentation.
6. Inspect related source code and dependencies.
7. Identify related Jira issues.

### Phase 2: Validate

1. Compare Jira and local specifications.
2. Verify the functional requirements.
3. Verify business rules and approved decisions.
4. Review acceptance criteria.
5. Identify unresolved questions.
6. Identify dependencies and blockers.
7. Identify conflicts between existing decisions and the new implementation.
8. Determine whether implementation can safely proceed.

If relevant information is missing or contradictory, ask the user before coding.

If a previously approved decision needs to change, follow Section 6.

### Phase 3: Initialize

1. Inspect the current Jira status.
2. Discover the available workflow transitions.
3. Transition the issue from To Do/Pending to In Progress.
4. Verify the transition.
5. Update the local specification status.
6. Inspect the Git working tree.

Do not modify source code before the initialization requirements are satisfied.

### Phase 4: Plan

1. Analyze the existing implementation.
2. Identify the files and modules involved.
3. Define the implementation steps.
4. Identify required tests.
5. Identify documentation that needs updating.
6. Identify potential technical risks.
7. Resolve any material conflicts through the user approval workflow.

### Phase 5: Implement

1. Follow the approved technical approach.
2. Implement the required functionality.
3. Apply established project conventions.
4. Follow clean code and software engineering principles.
5. Handle errors and edge cases.
6. Implement necessary migrations or data changes.
7. Avoid unnecessary modifications.
8. Update the local specification as decisions and progress evolve.
9. Request approval whenever a new material conflict or decision change is discovered.

### Phase 6: Test and validate

1. Create or update automated tests.
2. Execute the relevant test suites.
3. Run linting.
4. Run type checking.
5. Execute the production build when applicable.
6. Resolve implementation-related failures.
7. Review the changes for dead code, duplication, security issues, and performance concerns.

### Phase 7: Document

1. Update `.specs/requirements/`.
2. Update affected specifications from related tickets.
3. Synchronize relevant Jira descriptions and technical decisions.
4. Update external project documentation.
5. Verify that all documentation describes the actual implementation.

### Phase 8: Report

Provide the user with a final implementation report.

Do not automatically mark the issue as Done.

Keep the issue available for user review and acceptance.

## 18. Final report format

At the end of the implementation, provide a concise report using the following structure.

### Implementation summary

- Jira issue key and summary.
- Main functionality implemented.
- Important technical decisions.
- Previously documented decisions changed with user approval, if applicable.

### Modified files

List the relevant files created, modified, or deleted, with a brief explanation.

### Testing

Report the actual results of:

- Unit tests.
- Integration tests.
- Component tests, when applicable.
- Linting.
- Type checking.
- Build.

Distinguish successful executions from tests that were not run.

### Documentation

List the updated:

- Requirement specifications.
- Related ticket specifications.
- Project documentation.

### Remaining considerations

Document:

- Known limitations.
- Outstanding tasks.
- Manual verification requirements.
- Potential risks.
- Blockers, if any.

### Jira status

Report the actual Jira status after implementation.

Explicitly indicate that final acceptance and completion remain the user's responsibility.

## 19. Final constraints

The following rules are mandatory:

- Never implement a ticket without understanding its requirements.
- Never begin coding before successfully initializing the Jira issue.
- Never silently alter approved business rules or functional requirements.
- Never change previously approved decisions without explicit user approval.
- Never disregard existing project conventions.
- Never introduce unnecessary complexity.
- Never leave avoidable dead code.
- Never ignore relevant automated tests.
- Never claim unexecuted tests have passed.
- Never leave relevant documentation outdated.
- Never modify unrelated Jira issues without justification and appropriate approval.
- Never automatically mark an issue as Done.
- Always preserve the user's existing work.
- Always report the actual implementation and verification results.

The final implementation must satisfy the ticket's acceptance criteria and all subsequently approved changes while preserving the project's architecture, quality, maintainability, and long-term evolution.