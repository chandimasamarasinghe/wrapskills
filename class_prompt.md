# Class Definition Build Prompt — `Rule-Obj-Class`

## Mandatory fresh branch setup

- When Branching: auto-derived - The actual branch name will be derived automatically during execution, based on the rule type, user-provided values, and relevant build context. and set the branch name to NEW_BRANCH_ID, and do not ask for NEW_BRANCH_ID.
- When is NOT Branching: auto-derived use the NEW_BRANCH_NAME for NEW_BRANCH_ID.
- Follow `methodology-rule-authoring` and the platform's branch-management workflow (including `D_pxCreateBranchAndAddToTopApplication` where available). Validate the ID and confirm the new branch is attached to the target application before authoring.
- Use the returned `branchID` for every rule creation, update, copy, and dependency write in this build. Never write to a base ruleset or fall back to an existing branch if branch creation fails.
- If branch creation cannot be completed, stop and report the blocker before making any rule changes.
Use [`AppContext.md`](AppContext.md) as the target application context.


## User Input

### Required inputs
- Exact class name: [CLASS_NAME]
- Class purpose: [PURPOSE]
- Kind (`work subclass`, `data class`, `embedded class`, `abstract class`, or `class-group root`): [CLASS_KIND]
- Parent class: [PARENT_CLASS]
- Class-group indicator (`HASCLASSGROUP`, `ISCLASSGROUP`, `NOCLASSGROUP`): [CLASS_GROUP_INDICATOR]
- Business key properties, including composite order: [KEY_PROPERTIES]

### Optional or conditional inputs
- Class group root, when required: [CLASS_GROUP_ROOT_OR_NONE]
- Ruleset dependencies, if explicitly required: [DEPENDENCIES_OR_NONE]

## Agent instructions
Load `methodology-rule-authoring` and `rules-rule-obj-class`. Use the matching top-level example and verify the parent and class-group root exist. Confirm the intended key before creation; `pyKeyDefList` should be set correctly in the initial create, before any table/data-page provisioning. Do not make key changes casually after persistence. Create on the confirmed branch, read back, and verify inheritance, class-group settings, and keys. Do not use this rule to bypass the Data Designer requirement for creating a Data Object.
