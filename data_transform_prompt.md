# Data Transform Build Prompt — `Rule-Obj-Model`

## Mandatory fresh branch setup

- When Branching: auto-derived - The actual branch name will be derived automatically during execution, based on the rule type, user-provided values, and relevant build context. and set the branch name to NEW_BRANCH_ID, and do not ask for NEW_BRANCH_ID.
- When is NOT Branching: auto-derived use the NEW_BRANCH_NAME for NEW_BRANCH_ID.
- Follow `methodology-rule-authoring` and the platform's branch-management workflow (including `D_pxCreateBranchAndAddToTopApplication` where available). Validate the ID and confirm the new branch is attached to the target application before authoring.
- Use the returned `branchID` for every rule creation, update, copy, and dependency write in this build. Never write to a base ruleset or fall back to an existing branch if branch creation fails.
- If branch creation cannot be completed, stop and report the blocker before making any rule changes.
Use [`AppContext.md`](AppContext.md) as the target application context.


## User Input

### Required inputs
- Data Transform name and label: [TRANSFORM_NAME_AND_LABEL]
- Applies-to class: [CLASS_NAME]
- Format (`Clipboard` or `JSON`): [FORMAT]
- Purpose and execution context: [PURPOSE_AND_CONTEXT]
- Ordered actions, conditions, and target/source paths: [TRANSFORM_STEPS]
- Pages and classes: [PAGES_AND_CLASSES]
- Properties used or set: [PROPERTY_INVENTORY]

### Optional or conditional inputs
- Parameters (name, type, direction, required): [PARAMETERS_OR_NONE]
- JSON sample/schema, if JSON format: [JSON_SAMPLE_OR_NOT_APPLICABLE]

## Agent instructions
Load `methodology-rule-authoring` and `rules-rule-obj-model`. Ensure target properties exist before creating SET mappings. Use a top-level example matching format and action patterns. For JSON format, first load `rules-rule-obj-model/references/json-data-transforms`; JSON Data Transforms need a Clipboard-format wrapper when called by a Data Page. Use complete, ordered branch logic and ensure each branch sets all required outputs. Create on the selected branch, read back, and verify action structure and referenced pages/properties.
