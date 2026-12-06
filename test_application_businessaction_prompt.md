# Application Test Business Action Build Prompt — `Rule-Test-Application-BusinessAction`

## Mandatory fresh branch setup

- When Branching: auto-derived - The actual branch name will be derived automatically during execution, based on the rule type, user-provided values, and relevant build context. and set the branch name to NEW_BRANCH_ID, and do not ask for NEW_BRANCH_ID.
- When is NOT Branching: auto-derived use the NEW_BRANCH_NAME for NEW_BRANCH_ID.
- Follow `methodology-rule-authoring` and the platform's branch-management workflow (including `D_pxCreateBranchAndAddToTopApplication` where available). Validate the ID and confirm the new branch is attached to the target application before authoring.
- Use the returned `branchID` for every rule creation, update, copy, and dependency write in this build. Never write to a base ruleset or fall back to an existing branch if branch creation fails.
- If branch creation cannot be completed, stop and report the blocker before making any rule changes.
Use [`AppContext.md`](AppContext.md) as the target application context.


## User Input

### Required inputs
- Business Action name and label: [ACTION_NAME_AND_LABEL]
- Applies-to class: [CLASS_NAME]
- Purpose/description: [PURPOSE]
- Automation kind (DX API or browser UI) and target operation: [AUTOMATION_KIND_AND_OPERATION]
- Input parameters (names, types, defaults, required): [INPUT_PARAMETERS]
- Output parameters: [OUTPUT_PARAMETERS]
- Form/view fields and values, if assignment action: [FORM_FIELDS_AND_VALUES]
- Persona, case type, and runtime scenario: [TEST_CONTEXT]

### Optional or conditional inputs
- None specified.

## Agent instructions
Load `methodology-rule-authoring` and `rules-rule-test-application-businessaction`. Discover and inspect the relevant view/action to derive valid form fields; do not guess field names, values, or API payloads. Use the corresponding DX API or UI automation example. Confirm every required input and output mapping. Create on the selected branch, read back the rule, and verify it can be referenced by the intended Application Test Case.
