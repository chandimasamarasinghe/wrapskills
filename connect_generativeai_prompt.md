# Generative AI Connector Build Prompt — `Rule-Connect-GenerativeAI`

## Mandatory fresh branch setup

- When Branching: auto-derived - The actual branch name will be derived automatically during execution, based on the rule type, user-provided values, and relevant build context. and set the branch name to NEW_BRANCH_ID, and do not ask for NEW_BRANCH_ID.
- When is NOT Branching: auto-derived use the NEW_BRANCH_NAME for NEW_BRANCH_ID.
- Follow `methodology-rule-authoring` and the platform's branch-management workflow (including `D_pxCreateBranchAndAddToTopApplication` where available). Validate the ID and confirm the new branch is attached to the target application before authoring.
- Use the returned `branchID` for every rule creation, update, copy, and dependency write in this build. Never write to a base ruleset or fall back to an existing branch if branch creation fails.
- If branch creation cannot be completed, stop and report the blocker before making any rule changes.
Use [`AppContext.md`](AppContext.md) as the target application context.


## User Input

### Required inputs
- Connector name: [CONNECTOR_NAME]
- Applies-to class: [APPLIES_TO_CLASS]
- Label/description: [LABEL_AND_DESCRIPTION]
- Use case: [USE_CASE]
- Expected response entity (`Custom`, `Single`, or `List`): [RESPONSE_ENTITY]
- User prompt FieldValue name or use default: [USER_PROMPT_FIELDVALUE]
- System prompt FieldValue name or use default: [SYSTEM_PROMPT_FIELDVALUE]
- Model preference / parameters / temperature: [MODEL_AND_PARAMETERS]
- Include attachment or PII redaction: [ATTACHMENT_AND_PII_SETTINGS]
- Response fields and full nested paths, if structured: [RESPONSE_FIELDS_OR_NARRATIVE]

### Optional or conditional inputs
- List name, only for root List response: [LIST_NAME_OR_NOT_APPLICABLE]
- Customize system prompt? If yes, specify exact prompt: [CUSTOM_SYSTEM_PROMPT_OR_NO]
- Input parameters: [PARAMETERS_OR_NONE]

## Agent instructions
Load `methodology-rule-authoring`, `rules-rule-connect-generativeai`, and `rules-rule-obj-fieldvalue` if prompt FieldValues must be created. Verify selected prompt FieldValues exist on the class hierarchy; use platform defaults when no custom values are requested. If customizing the system prompt, obtain the exact content from the user. Verify every response property and intermediate Page/PageList exists with the correct class and mode before connector creation. For model choices use environment-authoritative metadata; do not invent model IDs. Follow response-shape rules and the closest example, including full paths for nested fields and root-list conventions. Create dependencies first, author on the confirmed branch, and read back the connector. Do not test external services unless explicitly requested.
