# Attachment Category Build Prompt — `Rule-Obj-AttachmentCategory`

## Mandatory fresh branch setup

- When Branching: auto-derived - The actual branch name will be derived automatically during execution, based on the rule type, user-provided values, and relevant build context. and set the branch name to NEW_BRANCH_ID, and do not ask for NEW_BRANCH_ID.
- When is NOT Branching: auto-derived use the NEW_BRANCH_NAME for NEW_BRANCH_ID.
- Follow `methodology-rule-authoring` and the platform's branch-management workflow (including `D_pxCreateBranchAndAddToTopApplication` where available). Validate the ID and confirm the new branch is attached to the target application before authoring.
- Use the returned `branchID` for every rule creation, update, copy, and dependency write in this build. Never write to a base ruleset or fall back to an existing branch if branch creation fails.
- If branch creation cannot be completed, stop and report the blocker before making any rule changes.
Use [`AppContext.md`](AppContext.md) as the target application context.


## User Input

### Required inputs
- Category name (`pyCategoryName`): [CATEGORY_NAME]
- Scope class (broadest appropriate existing class): [CLASS_NAME]
- Label/description: [LABEL_AND_DESCRIPTION]
- Allowed attachment kinds (file, URL, note, correspondence, screenshot, scanned document): [ATTACHMENT_TYPES]
- Enable attachment-level security: [SECURITY_ENABLED]

### Optional or conditional inputs
- Existing privileges and/or When rules for each action: [SECURITY_REFERENCES_OR_NONE]
- Companion attachment property, if applicable: [PROPERTY_NAME_OR_NONE]

## Agent instructions
Load `methodology-rule-authoring` and `rules-rule-obj-attachmentcategory`. Verify the class and all referenced privileges/When rules exist and resolve. Set only attachment flags that differ from platform defaults; flags are string booleans. Each security entry must grant at least one permission. If this is for an attachment property, create one dedicated file-only category per property, with matching name and class, before creating the property. Use a matching example, write on the confirmed branch, and read back the complete result.
