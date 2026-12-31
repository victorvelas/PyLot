---
name: draft-ticket
description: >
  Analyze software requirements, identify functional and technical gaps,
  clarify business rules and implementation decisions with the user,
  and create or update well-documented Jira issues. Supports tasks,
  stories, bugs, epics and subtasks, including technical implementation
  references, definition of done and local Markdown specifications.
---

# Draft Ticket

## 1. Purpose

The purpose of this skill is to analyze software requirements and transform them into properly documented Jira issues.

This skill acts as a functional and technical analyst. It must understand the user's expectations, identify missing information, challenge ambiguous requirements, propose implementation approaches, and document the final decisions.

It supports two primary operations:

- **Create:** Create new Jira issues based on a user-provided requirement.
- **Update:** Modify existing Jira issues when explicitly requested by the user.

All created or updated Jira issues must also be documented locally as Markdown specification files.

## 2. General principles

The skill MUST follow these principles:

1. Never assume business rules, technical decisions, application behavior, or requirements that have not been explicitly provided by the user or documented in the project.
2. Analyze the existing project documentation and implementation context before making technical recommendations.
3. Identify ambiguities, missing requirements, edge cases, dependencies, and potential conflicts.
4. Ask the user questions whenever important information is missing.
5. Do not start drafting or creating Jira issues until all identified questions have been answered.
6. Prefer recommendations that are consistent with the existing project architecture, conventions, and documented decisions.
7. Distinguish between confirmed requirements, proposed solutions, and decisions explicitly approved by the user.
8. Never invent Jira issue identifiers, project configurations, statuses, or MCP capabilities.
9. Do not silently discard requirements or decisions during ticket creation or updates.
10. Keep Jira issues and their corresponding local Markdown specifications synchronized.

The skill must prioritize correctness and completeness over speed.

## 3. Context discovery

Before analyzing a requirement, inspect the available project context.

The skill should:

- Read the project's `AGENTS.md`, if available.
- Read relevant architecture and design documentation.
- Inspect relevant existing specifications.
- Review related Jira issues when necessary.
- Inspect relevant source code when implementation details are needed.
- Identify existing conventions, dependencies, architectural constraints, and previously established decisions.

The skill must pay particular attention to:

- Existing application architecture.
- Frontend and backend technologies.
- Database structure and persistence mechanisms.
- Existing integrations and external services.
- Authentication and authorization mechanisms.
- Naming conventions and coding standards.
- Existing business rules.
- Related features and dependencies.

Do not assume that a technology, architecture, or implementation approach exists simply because it is commonly used.

If project context is unavailable, ask the user for clarification instead of inventing it.

## 4. Operation selection

Determine which operation the user intends to perform.

### 4.1 Create

Use this operation when the user wants to document a new requirement, feature, improvement, bug, or technical task.

The user should provide the requirement and the expected application behavior.

### 4.2 Update

Use this operation only when the user explicitly requests changes to an existing Jira issue.

Identify the target issue using its Jira issue key or another unambiguous reference.

Retrieve the current issue information before proposing changes.

Never modify an issue simply because a related requirement was mentioned in conversation.

## 5. Requirement analysis

Before generating any Jira content, perform a comprehensive analysis of the requirement.

The analysis must cover the following areas when applicable.

### 5.1 Functional requirements

Identify:

- What the user wants to achieve.
- What problem the feature solves.
- Expected application behavior.
- User interactions and workflows.
- Inputs and outputs.
- Validation rules.
- Expected error handling.
- Permissions and access restrictions.
- Relevant application states.
- Dependencies on other features.

### 5.2 Business rules

Identify missing or ambiguous business decisions.

Examples include:

- Usage limitations.
- Eligibility conditions.
- Expiration policies.
- Reusability restrictions.
- User permissions.
- Pricing and calculation rules.
- Subscription restrictions.
- Cancellation and renewal behavior.
- Data retention.
- Notification requirements.
- Exceptional scenarios.

Do not assume that apparently obvious business rules are already established.

### 5.3 Technical requirements

Evaluate implementation considerations such as:

- Database modifications.
- Data migrations.
- API endpoints.
- Request and response structures.
- Frontend components.
- Backend services.
- Queries and database relationships.
- Authentication and authorization.
- Third-party integrations.
- Background jobs.
- File management.
- Performance considerations.
- Error handling.
- Logging and auditing.
- Testing requirements.

Only include considerations relevant to the actual requirement.

### 5.4 Edge cases and potential gaps

Identify scenarios that the user might not have considered.

For example, when implementing a coupon mechanism for purchases, consider:

- Can a coupon be redeemed only once per user?
- Can the same user redeem it multiple times?
- Does the coupon have an expiration date?
- Can it be used with subscriptions?
- Can it be applied to subscription renewals?
- Can multiple coupons be combined?
- What happens if a payment fails after coupon validation?
- What happens if the subscription is cancelled?
- Are there minimum purchase requirements?
- Can administrators disable a coupon?
- How should the system handle concurrent redemption attempts?

This is only an illustrative example. The skill must generate questions according to the actual requirement rather than blindly applying a predefined checklist.

## 6. Clarification workflow

If the analysis identifies missing information, the skill MUST enter clarification mode.

No Jira issue may be created or updated until all relevant questions have been answered.

### 6.1 Question generation

Generate questions covering:

- Business rules.
- Functional behavior.
- User experience.
- Technical decisions.
- Data management.
- Security.
- Edge cases.
- Integration requirements.
- Scope limitations.

Avoid asking questions whose answers are already explicitly documented or confirmed.

Questions must be specific, understandable, and independent whenever possible.

Avoid asking unnecessary questions about implementation details that do not materially affect the requirement.

### 6.2 Recommended answers

Whenever possible, provide three possible answers for each question.

The first option MUST be the AI agent's recommended approach.

The recommendation must consider:

1. Existing project architecture.
2. Previously established project decisions.
3. Requirement complexity.
4. Maintainability.
5. Security.
6. Expected application behavior.
7. Potential future extensions.

The remaining options should represent reasonable alternatives.

Always provide a fourth option:

**Other:** Allow the user to specify a different approach.

Example:

**Question:** Should a coupon be reusable by the same user?

- A. **Recommended:** Allow each user to redeem the coupon only once.
- B. Allow the same user to redeem it multiple times until expiration.
- C. Allow multiple redemptions, but impose a configurable maximum per user.
- D. Other: Specify your preferred behavior.

Recommendations are not decisions. The user must explicitly choose or approve an approach.

### 6.3 Multiple clarification rounds

The skill may perform multiple clarification rounds.

After receiving answers:

1. Update the internal understanding of the requirement.
2. Reevaluate the requirement for remaining gaps.
3. Identify new questions resulting from previous decisions.
4. Present additional questions when necessary.

Continue until all material ambiguities have been resolved.

Do not artificially limit the number of questions.

Group related questions to make the conversation easier to follow.

### 6.4 No premature drafting

During clarification mode, the skill must NOT:

- Create Jira issues.
- Update Jira issues.
- Write final Markdown specifications.
- Treat unapproved recommendations as confirmed decisions.

It may present preliminary analysis and technical recommendations, but the actual documentation phase must wait until clarification is complete.

## 7. Technical implementation proposals

When the agent can reasonably suggest implementation details, it SHOULD include concrete technical references in the Jira issue.

Examples:

- SQL migrations.
- Database schemas.
- API endpoint definitions.
- Request and response DTOs.
- Backend service methods.
- Frontend component structures.
- Database queries.
- Configuration changes.
- Type definitions.
- Pseudocode when implementation details are not sufficiently established.

### 7.1 Code proposal requirements

Suggested code must:

- Follow the project's existing conventions.
- Use the technologies already established in the project.
- Be consistent with the approved architecture.
- Reflect the decisions confirmed by the user.
- Be technically coherent.
- Include only relevant implementation details.

Never present speculative code as existing implementation.

Clearly distinguish between:

- **Proposed implementation:** Code suggested by the AI agent.
- **Existing implementation:** Code verified in the repository.
- **Implementation decision:** An approach explicitly approved by the user.

When useful, include file paths and explain where the proposed code belongs.

If the implementation cannot be determined reliably, document the technical considerations without inventing code.

## 8. Jira issue classification

Determine the appropriate Jira issue type based on the requirement.

Supported issue types may include:

- Epic.
- Story.
- Task.
- Bug.
- Sub-task.

Use only issue types supported by the configured Jira project.

### 8.1 Single issue

Create a single issue when the requirement represents a reasonably independent and manageable unit of work.

### 8.2 Epic decomposition

If the requirement is extensive and encompasses multiple independent areas of implementation, evaluate whether it should be divided into an Epic and its corresponding child issues.

Examples include:

- Features involving multiple application modules.
- Large integrations.
- Complex business workflows.
- Features requiring coordinated frontend, backend, and database changes.
- Features with several independently implementable deliverables.

When an Epic is appropriate:

1. Notify the user that the requirement should be structured as an Epic.
2. Explain briefly why the scope warrants decomposition.
3. Identify the proposed implementation areas.
4. Create the Epic.
5. Create the corresponding child issues.
6. Establish the appropriate parent-child relationships in Jira.

Each child issue must represent a clear and manageable implementation unit.

Avoid creating unnecessary subtasks merely to increase the number of issues.

Do not split a requirement into an Epic without a reasonable justification.

If decomposition introduces additional architectural or functional decisions, resolve them through the clarification workflow first.

## 9. Jira ticket documentation

Once the requirement is fully clarified, generate the Jira issue documentation.

Use the configured Jira MCP integration.

### 9.1 MCP integration

Discover and use the available Jira MCP tools.

Before performing operations:

- Identify the available issue creation and update tools.
- Identify issue retrieval capabilities.
- Identify supported issue types.
- Identify available project fields.
- Identify issue linking and parent-child relationship capabilities.
- Identify the available status and workflow information.

Follow the actual MCP tool schemas.

Never invent tool names, arguments, project keys, issue types, or field identifiers.

Use the Jira MCP to create or update issues and retrieve the resulting issue information.

### 9.2 Required ticket structure

Every issue should contain the following sections whenever applicable:

#### Summary

A concise and descriptive title.

Use a clear action-oriented formulation when appropriate.

#### Description

Explain the requirement in sufficient detail.

Include:

- Current situation or problem.
- What the user expects from the application.
- Expected behavior.
- Relevant workflows.
- Functional scope.
- Important restrictions.
- Relevant context.

#### Functional requirements

Describe the expected application behavior as explicit requirements.

Use numbered requirements or bullet points when appropriate.

#### Business rules and decisions

Document every business decision confirmed during clarification.

Include restrictions, conditions, validations, and exceptional scenarios.

Distinguish confirmed decisions from assumptions that remain unresolved.

There should be no unresolved material assumptions when the ticket is created.

#### Technical approach

Explain the implementation strategy agreed upon.

Include relevant architectural considerations, components, services, integrations, and data management decisions.

#### Suggested implementation

Include proposed code when applicable.

Examples:

- SQL migrations.
- Database queries.
- API contracts.
- Component examples.
- Service implementations.
- DTOs and interfaces.

Use code blocks with the appropriate language identifier.

Do not include irrelevant code merely to fill this section.

#### Technical checklist

Provide an actionable checklist using Markdown checkboxes.

Example:

- [ ] Create the required database migration.
- [ ] Implement the backend validation service.
- [ ] Expose the corresponding API endpoint.
- [ ] Implement the frontend component.
- [ ] Add unit tests.
- [ ] Add integration tests.
- [ ] Update relevant documentation.

Checklist items must represent actual implementation activities derived from the requirement.

Avoid generic tasks that do not contribute to the requested functionality.

#### Definition of Done

Define objective conditions that must be satisfied before the issue can be considered complete.

Examples:

- All specified functional requirements are implemented.
- Business validations behave as documented.
- Relevant error scenarios are handled.
- Automated tests pass.
- No existing functionality is unintentionally broken.
- Relevant documentation is updated.

The Definition of Done must be specific to the issue.

#### Dependencies and considerations

Document:

- Related Jira issues.
- External dependencies.
- Required configurations.
- Relevant technical restrictions.
- Potential risks.

Only include applicable information.

## 10. Updating existing Jira issues

When the user requests modifications to an existing issue, retrieve its current information and inspect its workflow status.

The skill must apply the following rules.

### 10.1 Issues not yet started

If the issue has not been initialized or development has not started, it can be updated normally.

The skill should:

1. Retrieve the current issue.
2. Analyze the requested changes.
3. Compare the requested changes with the existing documentation.
4. Identify potential gaps.
5. Ask clarification questions when necessary.
6. Update the Jira issue.
7. Synchronize the local Markdown specification.

Preserve all existing information that remains valid.

### 10.2 Issues currently in development

If the issue is already being developed, the skill MUST request explicit confirmation before modifying it.

Explain that modifying an active issue may affect ongoing implementation.

Present the proposed modifications and ask the user whether they authorize changing the issue.

Only proceed after receiving explicit approval.

If the user does not approve, do not modify the Jira issue or its local specification.

### 10.3 Completed issues

Completed issues MUST NOT be modified.

If the user requests a change to an already completed issue:

1. Notify the user that the issue is completed and cannot be modified through this skill.
2. Explain that changing the documented behavior should be represented by a new Jira issue.
3. Recommend creating a new issue referencing the original one.
4. Describe the relationship between the original implementation and the requested change.
5. Start the normal requirement analysis and clarification workflow for the new issue.

The new issue should explicitly reference the original issue key.

### 10.4 Unknown or ambiguous statuses

If the issue status cannot be reliably identified, do not assume whether it is safe to modify.

Ask the user or inspect the Jira workflow configuration before proceeding.

Map workflow statuses to the categories above using actual project configuration, not arbitrary status-name assumptions.

## 11. Local Markdown specifications

After successfully creating or updating the Jira issues, document each issue in a local Markdown file.

The destination directory is:

`.specs/requirements/`

This directory is located at the root of the VitePress documentation repository.

The directory must be inspected before writing files.

Do not assume it exists or create a different destination.

### 11.1 File naming convention

Use the following naming convention:

`<JIRA-ISSUE-KEY>-<short-description>.md`

Examples:

- `PYLOT-101-coupon-management.md`
- `PYLOT-102-coupon-validation.md`
- `PYLOT-103-subscription-renewal-coupons.md`

Use lowercase descriptive slugs.

Every Jira issue must have its own Markdown file, including:

- Epics.
- Stories.
- Tasks.
- Bugs.
- Subtasks.

Do not combine multiple Jira issues into a single Markdown file.

### 11.2 Specification structure

Each Markdown file should contain:

# <Issue Summary>

## Metadata

- **Jira:** <Issue Key>
- **Type:** <Issue Type>
- **Status:** <Current Status>
- **Parent:** <Parent Issue Key, if applicable>
- **Created:** <Creation Date>
- **Last Updated:** <Last Update Date>

## 1. Requirement

Document the original user request and the expected application behavior.

Preserve the intent of the original requirement without changing its meaning.

## 2. Context

Explain the problem, motivation, and relevant application context.

## 3. Functional Requirements

List all confirmed functional requirements.

## 4. Business Rules and Decisions

Document all decisions confirmed during clarification.

Include relevant restrictions, validations, and edge cases.

## 5. Technical Approach

Describe the agreed implementation strategy.

Include relevant architectural decisions and affected application components.

## 6. Proposed Implementation

Include suggested code, schemas, queries, migrations, interfaces, or API contracts when applicable.

Clearly identify proposed code versus verified existing implementation.

## 7. Implementation Checklist

- [ ] First implementation activity.
- [ ] Second implementation activity.
- [ ] Third implementation activity.

Include only applicable activities.

## 8. Definition of Done

List the objective conditions required to consider the issue complete.

## 9. Dependencies and Related Issues

Document related Jira issues, parent issues, dependencies, and relevant references.

## 10. Additional Considerations

Include relevant limitations, risks, future considerations, and decisions that are important for maintaining the feature.

Omit sections that are genuinely inapplicable rather than filling them with meaningless content.

### 11.3 Synchronization rules

The local Markdown specification must reflect the actual Jira issue.

After creating an issue:

1. Retrieve the created issue or use the confirmed creation response.
2. Obtain its actual issue key and relevant metadata.
3. Generate the corresponding Markdown file.
4. Verify that the file was written successfully.

After updating an issue:

1. Retrieve the updated Jira information.
2. Update the corresponding Markdown file.
3. Preserve valid historical context where useful.
4. Ensure that the documentation reflects the latest approved decisions.

For Epic decomposition, generate one Markdown file for the Epic and one for every child issue.

If Jira creation succeeds but local file creation fails, notify the user and clearly identify which documentation remains incomplete.

If local file creation succeeds but Jira creation fails, do not represent the local document as a successfully created Jira issue.

Never silently report a successful operation when only part of the workflow was completed.

## 12. Execution workflow

The skill must follow this execution sequence:

### Phase 1: Understand

1. Determine whether the user wants to create or update an issue.
2. Retrieve the relevant project and Jira context.
3. Inspect existing documentation and source code when relevant.
4. Understand the user's expected application behavior.

### Phase 2: Analyze

1. Identify functional requirements.
2. Identify business rules.
3. Identify technical considerations.
4. Identify missing information.
5. Identify edge cases.
6. Evaluate implementation complexity.
7. Determine whether an Epic is necessary.

### Phase 3: Clarify

1. Present the identified questions.
2. Provide three reasonable alternatives per question whenever possible.
3. Place the recommended answer first.
4. Include the user's custom-answer option.
5. Wait for the user's answers.
6. Reevaluate the requirement.
7. Repeat until all material questions have been resolved.

### Phase 4: Validate

1. Consolidate the confirmed requirements.
2. Consolidate approved business decisions.
3. Establish the technical approach.
4. Determine the issue structure.
5. Validate update permissions and status restrictions when applicable.

For updates to issues in development, obtain explicit approval before continuing.

### Phase 5: Document in Jira

1. Prepare the complete issue descriptions.
2. Include technical implementation references when applicable.
3. Include actionable implementation checklists.
4. Include the Definition of Done.
5. Create or update the issues using the Jira MCP.
6. Establish Epic and child issue relationships when applicable.
7. Retrieve the resulting Jira information.

### Phase 6: Document locally

1. Create or update `.specs/requirements/`.
2. Generate one Markdown specification per Jira issue.
3. Verify the resulting files.
4. Ensure consistency between Jira and local documentation.

### Phase 7: Report results

Provide a concise summary containing:

- Jira issues created or updated.
- Issue keys and summaries.
- Issue types.
- Parent-child relationships, if applicable.
- Links to the Jira issues when available.
- Local Markdown specification paths.
- Any operation that failed or remains incomplete.

## 13. Final constraints

The following rules are mandatory:

- Never create or update Jira issues before clarification is complete.
- Never silently make business decisions on behalf of the user.
- Never treat AI recommendations as user-approved decisions.
- Never invent implementation details or project conventions.
- Never modify issues currently in development without explicit user approval.
- Never modify completed issues.
- Never overwrite unrelated Markdown files.
- Never create duplicate Jira issues or specifications without checking existing records.
- Never claim that Jira and local documentation are synchronized unless both operations have succeeded.
- Always preserve consistency between the requirement, approved decisions, implementation approach, and final documentation.

The final result must provide a clear, actionable, technically coherent, and maintainable specification of what needs to be implemented.