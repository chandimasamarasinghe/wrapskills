# UI Theme Build Prompt — `Rule-UI-Theme`

## Mandatory fresh branch setup

- When Branching: auto-derived - The actual branch name will be derived automatically during execution, based on the rule type, user-provided values, and relevant build context. and set the branch name to NEW_BRANCH_ID, and do not ask for NEW_BRANCH_ID.
- When is NOT Branching: auto-derived use the NEW_BRANCH_NAME for NEW_BRANCH_ID.
- Follow `methodology-rule-authoring` and the platform's branch-management workflow (including `D_pxCreateBranchAndAddToTopApplication` where available). Validate the ID and confirm the new branch is attached to the target application before authoring.
- Use the returned `branchID` for every rule creation, update, copy, and dependency write in this build. Never write to a base ruleset or fall back to an existing branch if branch creation fails.
- If branch creation cannot be completed, stop and report the blocker before making any rule changes.
Use [`AppContext.md`](AppContext.md) as the target application context.


## User Input

### Required inputs
- Named theme instance: [THEME_NAME]
- Display label: [LABEL]
- Requested design-token paths and new values: [TOKEN_CHANGES]
- Theme screens/components affected: [AFFECTED_VIEWS]
- Create new theme or update existing: [CREATE_OR_UPDATE]

### Optional or conditional inputs
- None specified.

## Agent instructions
Load `methodology-rule-authoring` and `rules-rule-ui-theme`; load `rules-rule-ui-view` for screen/layout changes. Find the named theme instance; do not confuse it with the `Rule-Obj-Class` anchor. Before updating, fetch the full rule and merge requested values into its existing JSON `pyDefinition`. Preserve the current token shape and all unrelated keys; do not invent token paths. For visual/layout changes, route to the view rule instead. Create/update on the selected branch, read back the full theme, and verify the complete token JSON remains intact.
