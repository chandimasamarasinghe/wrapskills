# Field Value Build Prompt — `Rule-Obj-FieldValue`

## Mandatory fresh branch setup

- When Branching: auto-derived - The actual branch name will be derived automatically during execution, based on the rule type, user-provided values, and relevant build context. and set the branch name to NEW_BRANCH_ID, and do not ask for NEW_BRANCH_ID.
- When is NOT Branching: auto-derived use the NEW_BRANCH_NAME for NEW_BRANCH_ID.
- Follow `methodology-rule-authoring` and the platform's branch-management workflow (including `D_pxCreateBranchAndAddToTopApplication` where available). Validate the ID and confirm the new branch is attached to the target application before authoring.
- Use the returned `branchID` for every rule creation, update, copy, and dependency write in this build. Never write to a base ruleset or fall back to an existing branch if branch creation fails.
- If branch creation cannot be completed, stop and report the blocker before making any rule changes.
Use [`AppContext.md`](AppContext.md) as the target application context.


## User Input

### Required inputs
- Applies-to class: [CLASS_NAME]
- Property family (`pyFieldName`, such as `pyMessageLabel`, `pyCaption`, `pyNotificationMessage`, `pyGenerativeAIPrompt`): [FIELD_NAME]
- Symbolic key (`pyFieldValue`): [FIELD_VALUE_KEY]
- Locale: [LOCALE]
- Localized text/content: [LOCALIZED_VALUE]
- Intended use and referencing rule: [USAGE_AND_CONSUMER]

### Optional or conditional inputs
- Numbered message parameters and defaults, if any: [PARAMETERS_OR_NONE]

## Agent instructions
Load `methodology-rule-authoring` and `rules-rule-obj-fieldvalue`. Verify the intended field family and consumer; `pyFieldValue` is the symbolic key and `pyLocalizedValue` is the displayed/content text. Preserve the parent key when overriding an inherited value. Do not create platform-internal `pxDecisioningClass` or `pzErrorMessage` values. For notification or GenAI prompts, follow the associated rule skill and verify naming consistency. Use a matching example, create on the confirmed branch, and read back the localized value and identity.
