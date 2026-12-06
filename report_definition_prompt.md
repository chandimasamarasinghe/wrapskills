# Report Definition Build Prompt — `Rule-Obj-Report-Definition`

## Mandatory fresh branch setup

- When Branching: auto-derived - The actual branch name will be derived automatically during execution, based on the rule type, user-provided values, and relevant build context. and set the branch name to NEW_BRANCH_ID, and do not ask for NEW_BRANCH_ID.
- When is NOT Branching: auto-derived use the NEW_BRANCH_NAME for NEW_BRANCH_ID.
- Follow `methodology-rule-authoring` and the platform's branch-management workflow (including `D_pxCreateBranchAndAddToTopApplication` where available). Validate the ID and confirm the new branch is attached to the target application before authoring.
- Use the returned `branchID` for every rule creation, update, copy, and dependency write in this build. Never write to a base ruleset or fall back to an existing branch if branch creation fails.
- If branch creation cannot be completed, stop and report the blocker before making any rule changes.
Use [`AppContext.md`](AppContext.md) as the target application context.


## User Input

### Required inputs
- Report name and label: [REPORT_NAME_AND_LABEL]
- Applies-to class: [CLASS_NAME]
- Report purpose and consuming view/data page: [PURPOSE_AND_CONSUMER]
- Columns (property, label, format, sort order): [COLUMNS]
- Filters/conditions and parameter inputs: [FILTERS_AND_PARAMETERS]
- Paging, chart, and summary requirements: [PAGING_CHART_SUMMARY]

### Optional or conditional inputs
- Joins/subreports, if needed: [JOINS_OR_SUBREPORTS]
- Aggregate/grouping/ranking/window behavior: [AGGREGATION_OR_NONE]

## Agent instructions
Load `methodology-rule-authoring` and `rules-rule-obj-report-definition`. Verify every referenced property, class, and parameter. Choose the closest top-level example (list, summary, aggregate, join, subreport, or chart) and preserve its payload shape. Clarify whether the report must be database-queryable and avoid inventing joins or expressions. Create on the selected branch, read back, and verify columns, filters, and parameter definitions.
