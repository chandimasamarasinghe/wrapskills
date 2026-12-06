# PegaUnit Test Case Build Prompt — `Rule-Test-Unit-Case`

## Mandatory fresh branch setup

- When Branching: auto-derived - The actual branch name will be derived automatically during execution, based on the rule type, user-provided values, and relevant build context. and set the branch name to NEW_BRANCH_ID, and do not ask for NEW_BRANCH_ID.
- When is NOT Branching: auto-derived use the NEW_BRANCH_NAME for NEW_BRANCH_ID.
- Follow `methodology-rule-authoring` and the platform's branch-management workflow (including `D_pxCreateBranchAndAddToTopApplication` where available). Validate the ID and confirm the new branch is attached to the target application before authoring.
- Use the returned `branchID` for every rule creation, update, copy, and dependency write in this build. Never write to a base ruleset or fall back to an existing branch if branch creation fails.
- If branch creation cannot be completed, stop and report the blocker before making any rule changes.
Use [`AppContext.md`](AppContext.md) as the target application context.


## User Input

### Required inputs
- Test case purpose/name: [TEST_NAME]
- Rule under test (type, class, exact rule name): [RULE_UNDER_TEST]
- Input parameters: [INPUT_PARAMETERS]
- Setup pages/data and classes: [SETUP_DATA]
- Expected results/assertion types and values: [ASSERTIONS]
- Whether test data must be cleaned up: [CLEANUP_SETTING]

### Optional or conditional inputs
- Setup/cleanup Activities and parameters, if any: [SETUP_AND_CLEANUP]

## Agent instructions
Load `methodology-rule-authoring` and `rules-rule-test-unit-case`, plus the skill for the rule under test. Inspect the exact rule and trace which pages its outputs modify before building assertions. Use only assertion types supported for the selected rule type and follow assertion-specific value quoting/casing. Prefer coverage in a focused test; add setup/cleanup where required, and enable cleanup for Constellation tests. Create on the confirmed branch, then execute PegaUnit when safe and report results.
