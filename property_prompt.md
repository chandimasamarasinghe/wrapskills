# Property Build Prompt — `Rule-Obj-Property`

## Mandatory fresh branch setup

- When Branching: auto-derived - The actual branch name will be derived automatically during execution, based on the rule type, user-provided values, and relevant build context. and set the branch name to NEW_BRANCH_ID, and do not ask for NEW_BRANCH_ID.
- When is NOT Branching: auto-derived use the NEW_BRANCH_NAME for NEW_BRANCH_ID.
- Follow `methodology-rule-authoring` and the platform's branch-management workflow (including `D_pxCreateBranchAndAddToTopApplication` where available). Validate the ID and confirm the new branch is attached to the target application before authoring.
- Use the returned `branchID` for every rule creation, update, copy, and dependency write in this build. Never write to a base ruleset or fall back to an existing branch if branch creation fails.
- If branch creation cannot be completed, stop and report the blocker before making any rule changes.
Use [`AppContext.md`](AppContext.md) as the target application context.


## User Input

### Required inputs
- Property name and label: [PROPERTY_NAME_AND_LABEL]
- Applies-to class: [CLASS_NAME]
- Mode (`String`, `Page`, `PageList`, `PageGroup`, `StringList`, `StringGroup`): [PROPERTY_MODE]
- Scalar type/display control, if `String`: [STRING_TYPE_AND_CONTROL]
- Required/optional and business meaning: [REQUIRED_AND_MEANING]

### Optional or conditional inputs
- Page class, if applicable: [PAGE_CLASS_OR_NONE]
- Dropdown choices, if applicable: [CHOICES_OR_NONE]
- Data Page reference/copy binding, if applicable: [DATA_PAGE_BINDING_OR_NONE]
- Attachment category, if applicable: [ATTACHMENT_CATEGORY_OR_NONE]

## Agent instructions
Load `methodology-rule-authoring` and `rules-rule-obj-property`; load classmetadata or attachment-category skills when relevant. Check the class hierarchy for existing properties and name collisions. Use API mode values, not Studio display labels, and verify property type before writing because property mode/type is immutable after creation. For paragraph fields, clarify plain text versus rich text; for dropdowns include all three prompt-list fields. For attachment properties, create a dedicated file-only category first. Use a matching top-level example, write on the selected branch, read back, and verify the persisted property type.
