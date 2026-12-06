# Application Test Case Build Prompt — `Rule-Test-Application-Case`

## Mandatory fresh branch setup

- When Branching: auto-derived - The actual branch name will be derived automatically during execution, based on the rule type, user-provided values, and relevant build context. and set the branch name to NEW_BRANCH_ID, and do not ask for NEW_BRANCH_ID.
- When is NOT Branching: auto-derived use the NEW_BRANCH_NAME for NEW_BRANCH_ID.
- Follow `methodology-rule-authoring` and the platform's branch-management workflow (including `D_pxCreateBranchAndAddToTopApplication` where available). Validate the ID and confirm the new branch is attached to the target application before authoring.
- Use the returned `branchID` for every rule creation, update, copy, and dependency write in this build. Never write to a base ruleset or fall back to an existing branch if branch creation fails.
- If branch creation cannot be completed, stop and report the blocker before making any rule changes.
Use [`AppContext.md`](AppContext.md) as the target application context.


## User Input

### Required inputs
- Test case name and label: [TEST_NAME_AND_LABEL]
- Gherkin scenario (Given/When/Then): [GHERKIN_SCENARIO]
- Case type(s) / application context: [CASE_TYPES]
- Expected stages, statuses, validation results: [EXPECTED_OUTCOMES]
- Test personas and global data: [TEST_PERSONAS_AND_DATA]

### Optional or conditional inputs
- Existing Business Actions, if known: [BUSINESS_ACTIONS]
- Test ruleset, if known: [TEST_RULESET_OR_AUTO_DISCOVER]

## Agent instructions
Load `methodology-rule-authoring` and `rules-rule-test-application-case`; load the Business Action skill when creating dependencies. Identify the application's test ruleset from the application stack. Discover and read all required Business Actions; their exact labels/classes and parameters must be used. Retrieve valid test personas when needed. Map Gherkin steps to ordered keywords and wire outputs to subsequent inputs with unique aliases. Classify cross-child-case scenarios as application tests. Create with `Pending-Review`, use Constellation cleanup settings as prescribed, write on the selected branch/test ruleset, and verify the complete case rule.
