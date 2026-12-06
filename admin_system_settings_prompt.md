# Application Setting Build Prompt — `Rule-Admin-System-Settings`

## Mandatory fresh branch setup

- When Branching: auto-derived - The actual branch name will be derived automatically during execution, based on the rule type, user-provided values, and relevant build context. and set the branch name to NEW_BRANCH_ID, and do not ask for NEW_BRANCH_ID.
- When is NOT Branching: auto-derived use the NEW_BRANCH_NAME for NEW_BRANCH_ID.
- Follow `methodology-rule-authoring` and the platform's branch-management workflow (including `D_pxCreateBranchAndAddToTopApplication` where available). Validate the ID and confirm the new branch is attached to the target application before authoring.
- Use the returned `branchID` for every rule creation, update, copy, and dependency write in this build. Never write to a base ruleset or fall back to an existing branch if branch creation fails.
- If branch creation cannot be completed, stop and report the blocker before making any rule changes.
Use [`AppContext.md`](AppContext.md) as the source of truth for the target application. Confirm the active application through Pega, then create and use a fresh branch for this build as described below.

## Goal

Create an Application Setting for application-level configuration. Do not create a Dynamic System Setting (`Data-Admin-System-Settings`).


## User Input

### Required inputs
- Setting name / purpose (`pyPurpose`): [SETTING_NAME]
- Owner (`pyOwner`, typically application-integration): [OWNER]
- Display label: [LABEL]
- Description: [DESCRIPTION]
- Sandbox (level 1): [SANDBOX_VALUE]
- Development (level 2): [DEVELOPMENT_VALUE]
- Quality assurance (level 3): [QA_VALUE]
- Staging (level 4): [STAGING_VALUE]
- Production (level 5): [PRODUCTION_VALUE]
- Value type (`String` or `Class`): [STRING_OR_CLASS]

### Optional or conditional inputs
- Value class, required only for `Class`: [VALUE_CLASS_OR_NOT_APPLICABLE]
- Existing category to reuse, if any: [EXISTING_CATEGORY_OR_NONE]
- Integration or connector that will consume this setting, if applicable: [CONSUMER_OR_NONE]

## Agent instructions

1. Load `methodology-rule-authoring` and `rules-rule-admin-system-settings`.
2. Confirm the application and whether the requested rule type is available; create the fresh branch before authoring.
3. Confirm the owner, purpose, label, value type, and environment values with the user if any are missing or ambiguous. For `Class`, require a valid value class and use the exact class-reference structure from the rule skill.
4. Use an existing category only when the user supplied its exact existing name. Otherwise omit `pySettingMetaData.pyCategoryName`; do not invent a category.
5. Create the `Rule-Admin-System-Settings` rule with branch-scoped authoring. Do not substitute a Dynamic System Setting if creation fails.
6. Read the created rule back with `get-rule(detail="full")` and verify its identity, owner, type, and environment values.
7. Report the rule key and any value deliberately left unset.
