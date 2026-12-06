# Ruleset Version Build Prompt — `Rule-RuleSet-Version`

## Mandatory fresh branch setup

- When Branching: auto-derived - The actual branch name will be derived automatically during execution, based on the rule type, user-provided values, and relevant build context. and set the branch name to NEW_BRANCH_ID, and do not ask for NEW_BRANCH_ID.
- When is NOT Branching: auto-derived use the NEW_BRANCH_NAME for NEW_BRANCH_ID.
- Follow `methodology-rule-authoring` and the platform's branch-management workflow (including `D_pxCreateBranchAndAddToTopApplication` where available). Validate the ID and confirm the new branch is attached to the target application before authoring.
- Use the returned `branchID` for every rule creation, update, copy, and dependency write in this build. Never write to a base ruleset or fall back to an existing branch if branch creation fails.
- If branch creation cannot be completed, stop and report the blocker before making any rule changes.
Use [`AppContext.md`](AppContext.md) as the target application context.


## User Input

### Required inputs
- Parent ruleset name: [RULESET_NAME]
- Version ID (`MM-mm-pp`): [VERSION_ID]
- Label and description: [LABEL_AND_DESCRIPTION]
- Branch version? (`true`/`false`): [IS_BRANCH_VERSION]

### Optional or conditional inputs
- Branch ID and origin, only for branch version: [BRANCH_ID_AND_ORIGIN_OR_NONE]
- Required ruleset/version dependencies (`Name:Version`): [DEPENDENCIES_OR_NONE]

## Agent instructions
Load `methodology-rule-authoring` and `rules-rule-ruleset-version`. Confirm exact version identity and whether this is a standard or branch version. For branch versions include the required branch fields; supply dependency strings only when requested and allow the server to mirror the dependency list. Do not set the derived `pyRuleSet` or `pyRuleSetVersion` identity fields. Use branch-scoped authoring and verify the created version.
