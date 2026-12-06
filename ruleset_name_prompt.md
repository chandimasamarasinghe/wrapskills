# Ruleset Name Build Prompt — `Rule-RuleSet-Name`

## Mandatory fresh branch setup

- When Branching: auto-derived - The actual branch name will be derived automatically during execution, based on the rule type, user-provided values, and relevant build context. and set the branch name to NEW_BRANCH_ID, and do not ask for NEW_BRANCH_ID.
- When is NOT Branching: auto-derived use the NEW_BRANCH_NAME for NEW_BRANCH_ID.
- Follow `methodology-rule-authoring` and the platform's branch-management workflow (including `D_pxCreateBranchAndAddToTopApplication` where available). Validate the ID and confirm the new branch is attached to the target application before authoring.
- Use the returned `branchID` for every rule creation, update, copy, and dependency write in this build. Never write to a base ruleset or fall back to an existing branch if branch creation fails.
- If branch creation cannot be completed, stop and report the blocker before making any rule changes.
Use [`AppContext.md`](AppContext.md) as the target application context.


## User Input

### Required inputs
- Ruleset name: [RULESET_NAME]
- Label and description: [LABEL_AND_DESCRIPTION]
- Type (`STANDARD` or `BRANCH`): [RULESET_TYPE]

### Optional or conditional inputs
- Branch ID and origin, only for branch type: [BRANCH_DETAILS_OR_NONE]

## Agent instructions
Load `methodology-rule-authoring` and `rules-rule-ruleset-name`. Confirm this is an explicitly requested ruleset-management operation and that the selected type matches the intended lifecycle. Branch rulesets require their branch ID and origin; do not improvise these. Use the matching standard/branch example and verify the resulting ruleset record. Do not use this prompt to bypass branch-scoped authoring for ordinary rules.
