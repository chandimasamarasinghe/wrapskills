# When Rule Build Prompt — `Rule-Obj-When`

## Mandatory fresh branch setup

- When Branching: auto-derived - The actual branch name will be derived automatically during execution, based on the rule type, user-provided values, and relevant build context. and set the branch name to NEW_BRANCH_ID, and do not ask for NEW_BRANCH_ID.
- When is NOT Branching: auto-derived use the NEW_BRANCH_NAME for NEW_BRANCH_ID.
- Follow `methodology-rule-authoring` and the platform's branch-management workflow (including `D_pxCreateBranchAndAddToTopApplication` where available). Validate the ID and confirm the new branch is attached to the target application before authoring.
- Use the returned `branchID` for every rule creation, update, copy, and dependency write in this build. Never write to a base ruleset or fall back to an existing branch if branch creation fails.
- If branch creation cannot be completed, stop and report the blocker before making any rule changes.
Use [`AppContext.md`](AppContext.md) as the target application context.


## User Input

### Required inputs
- When rule name and label: [WHEN_NAME_AND_LABEL]
- Applies-to class: [CLASS_NAME]
- Purpose: [PURPOSE]
- Conditions (property/parameter, operator, value, label): [CONDITIONS]
- Boolean logic and grouping (e.g. `A AND (B OR C)`): [LOGIC]

### Optional or conditional inputs
- Rule parameters (if any): [PARAMETERS_OR_NONE]

## Agent instructions
Load `methodology-rule-authoring`, `rules-rule-obj-when`, and `library-function-builder`. Select supported aliases from the shared library and copy their complete `pyFunctionData` templates; never use simplified condition rows. Build compiled and display expressions from the selected alias template. `pyLogic` must reference condition labels only. Use symbolic comparators where required by the alias. Create on the confirmed branch, read back, and verify logic and every condition/parameter.
