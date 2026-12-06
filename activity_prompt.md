# Activity Build Prompt — `Rule-Obj-Activity`

## Mandatory fresh branch setup

- When Branching: auto-derived - The actual branch name will be derived automatically during execution, based on the rule type, user-provided values, and relevant build context. and set the branch name to NEW_BRANCH_ID, and do not ask for NEW_BRANCH_ID.
- When is NOT Branching: auto-derived use the NEW_BRANCH_NAME for NEW_BRANCH_ID.
- Follow `methodology-rule-authoring` and the platform's branch-management workflow (including `D_pxCreateBranchAndAddToTopApplication` where available). Validate the ID and confirm the new branch is attached to the target application before authoring.
- Use the returned `branchID` for every rule creation, update, copy, and dependency write in this build. Never write to a base ruleset or fall back to an existing branch if branch creation fails.
- If branch creation cannot be completed, stop and report the blocker before making any rule changes.
Use [`AppContext.md`](AppContext.md) as the target application context.


## User Input

### Required inputs
- Activity name: [ACTIVITY_NAME]
- Applies-to class: [CLASS_NAME]
- Label and purpose: [LABEL_AND_PURPOSE]
- Processing goal and ordered steps: [ACTIVITY_STEPS]
- Parameters (name, type, direction, required): [PARAMETERS]
- Pages and classes: [PAGES_AND_CLASSES]
- Preconditions / step conditions: [PRECONDITIONS]
- Error handling and expected status: [ERROR_HANDLING]

### Optional or conditional inputs
- Queue Processor target, if enqueuing: [QUEUE_PROCESSOR_OR_NONE]

## Agent instructions
Load `methodology-rule-authoring` and `rules-rule-obj-activity`. Use a top-level activity example as a rigid template; load step-specific references/examples for the requested methods. Verify referenced properties, pages, activities, and Queue Processors exist. Do not use an Activity as a substitute for a declarative rule when the requested behavior belongs to another rule type. Create on the selected branch, read back the complete step list, and run relevant PegaUnit tests if available and safe.
