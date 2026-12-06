# AI Tool Build Prompt — `Rule-AI-Tool`

## Mandatory fresh branch setup

- When Branching: auto-derived - The actual branch name will be derived automatically during execution, based on the rule type, user-provided values, and relevant build context. and set the branch name to NEW_BRANCH_ID, and do not ask for NEW_BRANCH_ID.
- When is NOT Branching: auto-derived use the NEW_BRANCH_NAME for NEW_BRANCH_ID.
- Follow `methodology-rule-authoring` and the platform's branch-management workflow (including `D_pxCreateBranchAndAddToTopApplication` where available). Validate the ID and confirm the new branch is attached to the target application before authoring.
- Use the returned `branchID` for every rule creation, update, copy, and dependency write in this build. Never write to a base ruleset or fall back to an existing branch if branch creation fails.
- If branch creation cannot be completed, stop and report the blocker before making any rule changes.
Use [`AppContext.md`](AppContext.md) as the source of truth for the target application. Confirm the active application through Pega, then create and use a fresh branch for this build as described below.

## Goal

Create an AI Tool that can be referenced by a Pega AI Agent. This rule type requires Pega Infinity 25+ (08-25-01 or later); verify availability in the target environment before authoring.


## User Input

### Required inputs
- Tool name / purpose (`pyPurpose`): [TOOL_NAME]
- Label: [LABEL]
- Applies-to class: [APPLIES_TO_CLASS]
- Intent description (purpose, when to use, inputs, and output): [INTENT_DESCRIPTION]
- Backing category (choose one): [AGENT-BACKED | ACTIVITY-BACKED | BUDDY-BACKED | CASE-TYPE-BACKED | DATA-PAGE-BACKED | FLOW-ACTION-BACKED | SECTION-BACKED]
- Backing rule or resource name: [BACKING_RULE_NAME]
- Result retention policy (`ALWAYS_RETAIN`, `RETAIN_UNTIL_ACTIONED`, or `EPHEMERAL`): [RETENTION_POLICY]

### Optional or conditional inputs
- Backing class, if the selected category requires one: [BACKING_CLASS_OR_NOT_APPLICABLE]
- Browse/scoping class, if required by the environment: [BROWSE_CLASS_OR_NONE]
- Ask for user confirmation before execution (`true`/`false`), if applicable: [ASK_CONFIRMATION_OR_NOT_APPLICABLE]
- Confirmation message, required only when confirmation is enabled: [CONFIRMATION_MESSAGE_OR_NOT_APPLICABLE]
- Tool input parameters (repeat name, required/optional, and source mapping): [PARAMETERS_OR_NONE]
- Buddy type (`Internal` or `External`), only for Buddy-backed tools: [BUDDY_TYPE_OR_NOT_APPLICABLE]

## Agent instructions

1. Load `methodology-rule-authoring` and `rules-rule-ai-tool`.
2. Ask the user to choose a backing category if one is not explicitly selected. Do not infer it.
3. Discover eligible backing rules/resources using the AI Tool skill's category-specific source. Validate the selected rule name and class against that source and present available choices if the user has not selected a specific one.
4. Stop and ask the user how to proceed if the backing rule does not exist. Do not create a tool that references a missing backing rule.
5. Load required backing-rule parameters when applicable. Map all required parameters correctly in the tool parameter list and backing-page parameters, using each structure's distinct required-flag convention.
6. Apply category-specific field rules from the skill. For example, omit `pyAskConfirmation` for Flow Action-backed tools, exclude `pyIntentActionPage.pyClassName` where prohibited, and include `pyBuddyType` only for Buddy-backed tools.
7. Use the closest top-level example in the AI Tool skill. Create with branch-scoped authoring, then read back with `get-rule(detail="full")` and verify backing references and parameters.
8. Report the rule key, backing rule, and verification result.
