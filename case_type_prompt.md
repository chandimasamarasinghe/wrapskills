# Case Type Build Prompt — `Rule-Obj-CaseType`

## Mandatory fresh branch setup

- When Branching: auto-derived - The actual branch name will be derived automatically during execution, based on the rule type, user-provided values, and relevant build context. and set the branch name to NEW_BRANCH_ID, and do not ask for NEW_BRANCH_ID.
- When is NOT Branching: auto-derived use the NEW_BRANCH_NAME for NEW_BRANCH_ID.
- Follow `methodology-rule-authoring` and the platform's branch-management workflow (including `D_pxCreateBranchAndAddToTopApplication` where available). Validate the ID and confirm the new branch is attached to the target application before authoring.
- Use the returned `branchID` for every rule creation, update, copy, and dependency write in this build. Never write to a base ruleset or fall back to an existing branch if branch creation fails.
- If branch creation cannot be completed, stop and report the blocker before making any rule changes.
Use [`AppContext.md`](AppContext.md) as the target application context.


## User Input

### Required inputs
- Case type name and label: [CASE_TYPE_NAME_AND_LABEL]
- Work class name: [WORK_CLASS]
- Business process and case outcome: [PROCESS_AND_OUTCOME]
- Stages, ordered steps, and entry/exit criteria: [LIFECYCLE]
- Assignment owners / routing: [ASSIGNMENTS_AND_ROUTING]
- Data fields and embedded/referenced data: [DATA_MODEL]
- SLAs and escalation behavior: [SLAS]
- Child cases and dependencies: [CHILD_CASES]
- Starting process / creation method: [STARTING_PROCESS]
- Views, local actions, and access requirements: [VIEWS_ACTIONS_ACCESS]

### Optional or conditional inputs
- None specified.

## Agent instructions
Load `methodology-rule-authoring`, `methodology-case-data-modeling`, and `rules-rule-obj-casetype`; load other relevant skills for flows, views, properties, and SLAs. Confirm whether the required Work class exists; create it first only when requested, using the class skill and proper class-group/key decisions. Agree on the lifecycle before writing. Verify every referenced rule and property. Use the closest case-type example, create on the selected branch, and read back the full lifecycle. Do not create Data Objects through this flow; Data Designer is required for that operation.
