# Decision Table Build Prompt — `Rule-Declare-DecisionTable`

## Mandatory fresh branch setup

- When Branching: auto-derived - The actual branch name will be derived automatically during execution, based on the rule type, user-provided values, and relevant build context. and set the branch name to NEW_BRANCH_ID, and do not ask for NEW_BRANCH_ID.
- When is NOT Branching: auto-derived use the NEW_BRANCH_NAME for NEW_BRANCH_ID.
- Follow `methodology-rule-authoring` and the platform's branch-management workflow (including `D_pxCreateBranchAndAddToTopApplication` where available). Validate the ID and confirm the new branch is attached to the target application before authoring.
- Use the returned `branchID` for every rule creation, update, copy, and dependency write in this build. Never write to a base ruleset or fall back to an existing branch if branch creation fails.
- If branch creation cannot be completed, stop and report the blocker before making any rule changes.
Use [`AppContext.md`](AppContext.md) as the target application context.


## User Input

### Required inputs
- Rule name, label, and description: [NAME_LABEL_DESCRIPTION]
- Applies-to class: [CLASS_NAME]
- Inputs/condition columns (property or `Param.*`, type, label): [CONDITION_COLUMNS]
- Ordered decision rows (each column condition and result): [ORDERED_ROWS]
- Default result: [DEFAULT_RESULT]
- Evaluate all rows or use first match: [EVALUATION_MODE]
- Additional parameters or page-list paths: [PARAMETERS_OR_PAGE_LISTS]

### Optional or conditional inputs
- Result type / output property, if applicable: [RESULT_CONFIGURATION]

## Agent instructions
Load `methodology-rule-authoring` and `rules-rule-declare-decision-table`. Confirm every referenced property/parameter exists and clarify row order and default behavior. Encode each column's conditions and results as simple string arrays, with operator concatenated to the condition value; keep every condition-array length aligned with the result rows. Put the most specific rules first to avoid shadowing. Use a matching example for multi-result, allowed-value, or page-list cases. Create on the selected branch, read back, and verify column/result alignment and row precedence.
