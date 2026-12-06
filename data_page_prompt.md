# Data Page Build Prompt — `Rule-Declare-Pages`

## Mandatory fresh branch setup

- When Branching: auto-derived - The actual branch name will be derived automatically during execution, based on the rule type, user-provided values, and relevant build context. and set the branch name to NEW_BRANCH_ID, and do not ask for NEW_BRANCH_ID.
- When is NOT Branching: auto-derived use the NEW_BRANCH_NAME for NEW_BRANCH_ID.
- Follow `methodology-rule-authoring` and the platform's branch-management workflow (including `D_pxCreateBranchAndAddToTopApplication` where available). Validate the ID and confirm the new branch is attached to the target application before authoring.
- Use the returned `branchID` for every rule creation, update, copy, and dependency write in this build. Never write to a base ruleset or fall back to an existing branch if branch creation fails.
- If branch creation cannot be completed, stop and report the blocker before making any rule changes.
Use [`AppContext.md`](AppContext.md) as the target application context.


## User Input

### Required inputs
- Data Page name (`D_` prefix): [DATA_PAGE_NAME]
- Structure (`page` or `list`) and returned class: [STRUCTURE_AND_CLASS]
- Page type (`normal` read-only or `savable`): [PAGE_TYPE]
- Scope (`thread`, `requestor`, or `node`): [SCOPE]
- Source type and existing source rule: [SOURCE_TYPE_AND_RULE]
- Parameters (name, supported type, property binding, required/default): [PARAMETERS]
- Reload/caching behavior: [RELOAD_POLICY]
- Post-load activity or conditional source routing: [POST_LOAD_OR_ROUTING]

### Optional or conditional inputs
- Simulation requirements, if any: [SIMULATION_DETAILS_OR_NONE]
- Save plan, only for a savable page: [SAVE_PLAN_OR_NOT_APPLICABLE]

## Agent instructions
Load `methodology-rule-authoring` and `rules-rule-declare-pages`, plus skills for any referenced connector, Data Transform, Activity, or Report Definition. Verify all source rules and parameters exist before creating the Data Page. Use a `D_` name; for list pages, `pyClassName` is the item class, not `Code-Pega-List`. Choose a top-level example matching structure, source, and savability. Use the exact supported parameter type casing from the skill. Node scope is read-only and cannot be savable. Preserve existing disabled/simulated source metadata on updates. Create on the confirmed branch, read back, and verify source, parameters, scope, and save plan.
