# Class Metadata Build Prompt — `Rule-ClassMetadata`

## Mandatory fresh branch setup

- When Branching: auto-derived - The actual branch name will be derived automatically during execution, based on the rule type, user-provided values, and relevant build context. and set the branch name to NEW_BRANCH_ID, and do not ask for NEW_BRANCH_ID.
- When is NOT Branching: auto-derived use the NEW_BRANCH_NAME for NEW_BRANCH_ID.
- Follow `methodology-rule-authoring` and the platform's branch-management workflow (including `D_pxCreateBranchAndAddToTopApplication` where available). Validate the ID and confirm the new branch is attached to the target application before authoring.
- Use the returned `branchID` for every rule creation, update, copy, and dependency write in this build. Never write to a base ruleset or fall back to an existing branch if branch creation fails.
- If branch creation cannot be completed, stop and report the blocker before making any rule changes.
Use [`AppContext.md`](AppContext.md) as the target application context.


## User Input

### Required inputs
- Class name: [CLASS_NAME]
- Requested purpose/change: [CHANGE_DESCRIPTION]

### Optional or conditional inputs
- Primary/highlighted fields and order, if changing: [PRIMARY_FIELDS_OR_NONE]
- List Data Page binding, if applicable: [LIST_DATA_PAGE_OR_NONE]
- Lookup Data Page binding, if applicable: [LOOKUP_DATA_PAGE_OR_NONE]
- Savable Data Page binding, if applicable: [SAVABLE_DATA_PAGE_OR_NONE]
- Data type local actions, if applicable: [LOCAL_ACTIONS_OR_NONE]

## Agent instructions
Load `methodology-rule-authoring` and `rules-rule-classmetadata`. Find the existing metadata rule for the exact class; update it if present, otherwise create one. Verify all referenced Data Pages exist. For data classes, keep each data-page name binding paired with its corresponding embedded `*Info` snapshot and use the prescribed lookup parameter mapping. If changing primary fields, ensure the property exists and update the paired `pyPrimaryFields` view using `rules-rule-ui-view`; preserve existing entries and ordering unless the user requests a change. Use the matching top-level example, write to the confirmed branch, and read back all changed rules. Never create a Data Object via class metadata as a workaround for the unsupported Data Designer operation.
