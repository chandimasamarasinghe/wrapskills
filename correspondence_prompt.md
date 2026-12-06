# Correspondence Build Prompt — `Rule-Obj-Corr`

## Mandatory fresh branch setup

- When Branching: auto-derived - The actual branch name will be derived automatically during execution, based on the rule type, user-provided values, and relevant build context. and set the branch name to NEW_BRANCH_ID, and do not ask for NEW_BRANCH_ID.
- When is NOT Branching: auto-derived use the NEW_BRANCH_NAME for NEW_BRANCH_ID.
- Follow `methodology-rule-authoring` and the platform's branch-management workflow (including `D_pxCreateBranchAndAddToTopApplication` where available). Validate the ID and confirm the new branch is attached to the target application before authoring.
- Use the returned `branchID` for every rule creation, update, copy, and dependency write in this build. Never write to a base ruleset or fall back to an existing branch if branch creation fails.
- If branch creation cannot be completed, stop and report the blocker before making any rule changes.
Use [`AppContext.md`](AppContext.md) as the target application context.


## User Input

### Required inputs
- Stream name / rule name: [STREAM_NAME]
- Label/description: [LABEL_AND_DESCRIPTION]
- Correspondence type (`Email`, `Fax`, `Mail`, `PhoneText`): [CORR_TYPE]
- Applies-to class: [CLASS_NAME]
- Correspondence body/HTML and dynamic property references: [BODY_CONTENT]
- Post-generation action (`Send`, `Verify`, `Attach`): [NEXT_ACTION]

### Optional or conditional inputs
- Subject and recipient values, if relevant: [SUBJECT_AND_RECIPIENT]
- Email view mode (`basic`, `source`, `templated`): [EMAIL_VIEW_MODE_OR_NOT_APPLICABLE]
- Email template, if templated: [TEMPLATE_NAME_OR_NOT_APPLICABLE]
- Named pages/classes, privileges, and When rules: [REFERENCES_OR_NONE]

## Agent instructions
Load `methodology-rule-authoring` and `rules-rule-obj-corr`. Verify the selected `Rule-CorrType` exists and all referenced rules/classes resolve. For templated email, retrieve available templates and ask the user to select/confirm one before authoring; include both template name and stream. Preserve Pega markup and validate all references. Use the closest channel-specific example, create on the confirmed branch, and read back the rule. Never expose credentials or send correspondence during verification.
