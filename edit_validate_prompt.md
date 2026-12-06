# Edit Validate Build Prompt — `Rule-Edit-Validate`

## Mandatory fresh branch setup

- When Branching: auto-derived - The actual branch name will be derived automatically during execution, based on the rule type, user-provided values, and relevant build context. and set the branch name to NEW_BRANCH_ID, and do not ask for NEW_BRANCH_ID.
- When is NOT Branching: auto-derived use the NEW_BRANCH_NAME for NEW_BRANCH_ID.
- Follow `methodology-rule-authoring` and the platform's branch-management workflow (including `D_pxCreateBranchAndAddToTopApplication` where available). Validate the ID and confirm the new branch is attached to the target application before authoring.
- Use the returned `branchID` for every rule creation, update, copy, and dependency write in this build. Never write to a base ruleset or fall back to an existing branch if branch creation fails.
- If branch creation cannot be completed, stop and report the blocker before making any rule changes.
Use [`AppContext.md`](AppContext.md) as the target application context.


## User Input

### Required inputs
- Validation name (`pyValidateName`): [VALIDATION_NAME]
- Property/class context where it will be applied: [PROPERTY_AND_CLASS]
- Validation requirement and valid/invalid conditions: [VALIDATION_LOGIC]
- Error message or message key: [ERROR_MESSAGE]
- Expected behavior for blank/null values: [EMPTY_VALUE_BEHAVIOR]
- Any numeric/date bounds or examples: [BOUNDARIES_AND_EXAMPLES]

### Optional or conditional inputs
- None specified.

## Agent instructions
Load `methodology-rule-authoring` and `rules-rule-edit-validate`. This rule is globally available; its `pyClassName` is empty. Confirm the validation returns `true` when valid and `false` when invalid, and calls `theProperty.addMessage(...)` before returning false. Use the closest example and do not include unsafe or unreviewed Java code. Create on the confirmed branch, read back the rule, and report how to attach it to the intended property.
