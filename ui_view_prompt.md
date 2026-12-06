# UI View Build Prompt — `Rule-UI-View`

## Mandatory fresh branch setup

- When Branching: auto-derived - The actual branch name will be derived automatically during execution, based on the rule type, user-provided values, and relevant build context. and set the branch name to NEW_BRANCH_ID, and do not ask for NEW_BRANCH_ID.
- When is NOT Branching: auto-derived use the NEW_BRANCH_NAME for NEW_BRANCH_ID.
- Follow `methodology-rule-authoring` and the platform's branch-management workflow (including `D_pxCreateBranchAndAddToTopApplication` where available). Validate the ID and confirm the new branch is attached to the target application before authoring.
- Use the returned `branchID` for every rule creation, update, copy, and dependency write in this build. Never write to a base ruleset or fall back to an existing branch if branch creation fails.
- If branch creation cannot be completed, stop and report the blocker before making any rule changes.
Use [`AppContext.md`](AppContext.md) as the target application context.


## User Input

### Required inputs
- View name and label: [VIEW_NAME_AND_LABEL]
- Applies-to class: [CLASS_NAME]
- View purpose and placement: [PURPOSE_AND_PLACEMENT]
- Fields/regions, order, labels, and presentation: [VIEW_CONTENT]
- Backing properties and modes: [PROPERTY_INVENTORY]
- Visibility/required conditions and data sources: [CONDITIONS_AND_DATA_SOURCES]
- Related Flow Action, case stage, or class metadata: [RELATED_RULES]
- Existing view surfaces to preserve or update: [EXISTING_VIEW_SURFACES]

### Optional or conditional inputs
- None specified.

## Agent instructions
Load `methodology-rule-authoring`, `rules-rule-ui-view`, and `rules-rule-obj-property` when a backing property is missing. Inspect existing matching views and use the correct create/update workflow. Follow the view skill's required coordinated surfaces (including summary/primary-field pairing when applicable); do not update an unrelated view. Ensure all referenced properties, conditions, and data pages exist and use the matching example for the view type. Create/update on the selected branch, read back all affected view rules, and verify field wiring and ordering.
