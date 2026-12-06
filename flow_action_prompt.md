# Flow Action Build Prompt — `Rule-Obj-FlowAction`

## Mandatory fresh branch setup

- When Branching: auto-derived - The actual branch name will be derived automatically during execution, based on the rule type, user-provided values, and relevant build context. and set the branch name to NEW_BRANCH_ID, and do not ask for NEW_BRANCH_ID.
- When is NOT Branching: auto-derived use the NEW_BRANCH_NAME for NEW_BRANCH_ID.
- Follow `methodology-rule-authoring` and the platform's branch-management workflow (including `D_pxCreateBranchAndAddToTopApplication` where available). Validate the ID and confirm the new branch is attached to the target application before authoring.
- Use the returned `branchID` for every rule creation, update, copy, and dependency write in this build. Never write to a base ruleset or fall back to an existing branch if branch creation fails.
- If branch creation cannot be completed, stop and report the blocker before making any rule changes.
Use [`AppContext.md`](AppContext.md) as the target application context.


## User Input

### Required inputs
- Action name (`pyActionName`): [ACTION_NAME]
- Applies-to class and label: [CLASS_AND_LABEL]
- Use (`LOCALACTION`, `LOCALANDCONNECTOR`, `CONNECTORACTION`): [ACTION_USE]
- UI framework (`Constellation` or traditional HTML): [UI_FRAMEWORK]
- User inputs and form fields: [FORM_FIELDS]
- Guards (When/privilege), status update, routing behavior: [GUARDS_AND_BEHAVIOR]
- Page context and refresh behavior: [PAGE_CONTEXT_AND_REFRESH]
- View reference (`Rule-UI-View`) or section reference (`Rule-HTML-Section`): [VIEW_OR_SECTION]

### Optional or conditional inputs
- Pre-processing Activity/Data Transform: [PRE_PROCESSING_OR_NONE]
- Validation rule/activity: [VALIDATION_OR_NONE]
- Post-submit Data Transform / Activity: [POST_PROCESSING_OR_NONE]

## Agent instructions
Load `methodology-rule-authoring` and `rules-rule-obj-flowaction`, plus `rules-rule-ui-view` for Constellation or relevant supporting rule skills. For Constellation explicitly enable design-template and runtime-edit flags, and use `pyViewReference`; do not create a Rule-UI-Section. Set `pyUsedAs` explicitly and use the matching container type. Verify references and class. Keep pre-processing (before user input) distinct from post-submit behavior; `pyActionTransformRule` must reference a Data Transform. Use the closest example, write on the confirmed branch, and read back the action.
