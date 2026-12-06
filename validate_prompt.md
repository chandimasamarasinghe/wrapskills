# Validate Rule Build Prompt — `Rule-Obj-Validate`

## Mandatory fresh branch setup

- When Branching: auto-derived - The actual branch name will be derived automatically during execution, based on the rule type, user-provided values, and relevant build context. and set the branch name to NEW_BRANCH_ID, and do not ask for NEW_BRANCH_ID.
- When is NOT Branching: auto-derived use the NEW_BRANCH_NAME for NEW_BRANCH_ID.
- Follow `methodology-rule-authoring` and the platform's branch-management workflow (including `D_pxCreateBranchAndAddToTopApplication` where available). Validate the ID and confirm the new branch is attached to the target application before authoring.
- Use the returned `branchID` for every rule creation, update, copy, and dependency write in this build. Never write to a base ruleset or fall back to an existing branch if branch creation fails.
- If branch creation cannot be completed, stop and report the blocker before making any rule changes.
Use [`AppContext.md`](AppContext.md) as the target application context.


## User Input

### Required inputs
- Validate rule/activity name: [VALIDATE_NAME]
- Applies-to class: [CLASS_NAME]
- Mode (`ACTIVITY` declarative validation or `VALIDATE` step-driven): [VALIDATION_MODE]
- Properties to validate and their modes: [PROPERTY_VALIDATIONS]
- Required checks and conditional requirements: [REQUIRED_AND_CONDITIONAL_RULES]
- Business conditions/aliases and inputs: [CONDITIONS]
- Error messages and rule chaining: [MESSAGES_AND_CHAINING]

### Optional or conditional inputs
- None specified.

## Agent instructions
Load `methodology-rule-authoring`, `rules-rule-obj-validate`, and `library-function-builder` when function aliases are needed. Prefer declarative ACTIVITY mode unless the user requires procedural VALIDATE mode. Use only documented function aliases and copy their complete function-data templates; do not invent condition payload structures. Verify properties and referenced validate rules exist. Use a matching example, create on the confirmed branch, read back, and report the property attachment/configuration needed.
