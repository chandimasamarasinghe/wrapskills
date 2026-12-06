# Notification Build Prompt — `Rule-Notification`

## Mandatory fresh branch setup

- When Branching: auto-derived - The actual branch name will be derived automatically during execution, based on the rule type, user-provided values, and relevant build context. and set the branch name to NEW_BRANCH_ID, and do not ask for NEW_BRANCH_ID.
- When is NOT Branching: auto-derived use the NEW_BRANCH_NAME for NEW_BRANCH_ID.
- Follow `methodology-rule-authoring` and the platform's branch-management workflow (including `D_pxCreateBranchAndAddToTopApplication` where available). Validate the ID and confirm the new branch is attached to the target application before authoring.
- Use the returned `branchID` for every rule creation, update, copy, and dependency write in this build. Never write to a base ruleset or fall back to an existing branch if branch creation fails.
- If branch creation cannot be completed, stop and report the blocker before making any rule changes.
Use [`AppContext.md`](AppContext.md) as the target application context.


## User Input

### Required inputs
- Notification name / purpose: [NOTIFICATION_NAME]
- Applies-to class: [CLASS_NAME]
- Recipient context (`CURRENTPAGE`, `DATAPAGE`, or `PAGELIST`): [RECIPIENT_CONTEXT]
- Recipient source and identifier properties (Operator/Email): [RECIPIENT_SOURCE_AND_MAPPINGS]
- Enabled channels (`Email`, `Gadget`, `MobilePush`): [CHANNELS]
- Existing correspondence, display stream, push message FieldValue: [CHANNEL_CONTENT_RULES]
- Subject/body/push parameters and source mappings: [MESSAGE_PARAMETER_MAPPINGS]
- Category and user-preference behavior: [CATEGORY_AND_PREFERENCES]
- Existing supporting rules or permission requirements: [DEPENDENCIES]

### Optional or conditional inputs
- None specified.

## Agent instructions
Load `methodology-rule-authoring` and `rules-rule-notification`; also load `rules-rule-obj-corr` and `rules-rule-obj-fieldvalue` when applicable. Use `pzRecipients` for new rules, never populate both recipient arrays, and provide at least one recipient property mapping per recipient. Resolve all referenced data pages, FieldValues, correspondence rules, sections, and parameters before creating. Every channel must have its independent parameter mappings; disable unused channel entries explicitly. Follow the skill's multi-rule notification bundle and naming convention when creating backing rules. Create dependencies first on the confirmed branch, read back all artifacts, and verify recipient/channel references.
