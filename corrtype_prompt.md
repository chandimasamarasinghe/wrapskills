# Correspondence Type Build Prompt — `Rule-CorrType`

## Mandatory fresh branch setup

- When Branching: auto-derived - The actual branch name will be derived automatically during execution, based on the rule type, user-provided values, and relevant build context. and set the branch name to NEW_BRANCH_ID, and do not ask for NEW_BRANCH_ID.
- When is NOT Branching: auto-derived use the NEW_BRANCH_NAME for NEW_BRANCH_ID.
- Follow `methodology-rule-authoring` and the platform's branch-management workflow (including `D_pxCreateBranchAndAddToTopApplication` where available). Validate the ID and confirm the new branch is attached to the target application before authoring.
- Use the returned `branchID` for every rule creation, update, copy, and dependency write in this build. Never write to a base ruleset or fall back to an existing branch if branch creation fails.
- If branch creation cannot be completed, stop and report the blocker before making any rule changes.
Use [`AppContext.md`](AppContext.md) as the target application context.


## User Input

### Required inputs
- Correspondence channel (`Email`, `Fax`, `Mail`, or `PhoneText`): [CHANNEL]
- Correspondence type name: [CORRESPONDENCE_TYPE_NAME]
- Recipient address class (`Data-Address-*`): [ADDRESS_CLASS]
- Content class (`Data-Corr-*`): [CORRESPONDENCE_CLASS]
- Store correspondence as history (`true`/`false`): [STORE_HISTORY]
- Purpose/description: [PURPOSE]

### Optional or conditional inputs
- Optional initialization Data Transform (`pyCorrClassModel`): [DATA_TRANSFORM_OR_NONE]

## Agent instructions
Load `methodology-rule-authoring` and `rules-rule-corrtype`. This is a classless rule: do not supply an applies-to `pyClassName`. Confirm the address and correspondence classes exist and that the selected channel is supported. If a model is supplied, verify it exists and is appropriate for the correspondence class. Use a top-level example, create with the selected branch, read back the rule, and report its key fields.
