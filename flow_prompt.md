# Flow Build Prompt — `Rule-Obj-Flow`

## Mandatory fresh branch setup

- When Branching: auto-derived - The actual branch name will be derived automatically during execution, based on the rule type, user-provided values, and relevant build context. and set the branch name to NEW_BRANCH_ID, and do not ask for NEW_BRANCH_ID.
- When is NOT Branching: auto-derived use the NEW_BRANCH_NAME for NEW_BRANCH_ID.
- Follow `methodology-rule-authoring` and the platform's branch-management workflow (including `D_pxCreateBranchAndAddToTopApplication` where available). Validate the ID and confirm the new branch is attached to the target application before authoring.
- Use the returned `branchID` for every rule creation, update, copy, and dependency write in this build. Never write to a base ruleset or fall back to an existing branch if branch creation fails.
- If branch creation cannot be completed, stop and report the blocker before making any rule changes.
Use [`AppContext.md`](AppContext.md) as the target application context.


## User Input

### Required inputs
- Flow name (`pyFlowType`): [FLOW_NAME]
- Work class and label: [WORK_CLASS_AND_LABEL]
- Purpose and completion outcome: [PURPOSE_AND_OUTCOME]
- Ordered shapes, connectors, and routing conditions: [FLOW_STEPS_AND_ROUTING]
- Assignment actions and views: [ASSIGNMENTS_AND_VIEWS]
- Utility activities / data transforms: [AUTOMATIONS]
- SLA references: [SLA_REFERENCES]
- Draft mode or runtime-edit requirements: [DRAFT_AND_RUNTIME_SETTINGS]
- Error paths and alternate outcomes: [ERROR_PATHS]

### Optional or conditional inputs
- None specified.

## Agent instructions
Load `methodology-rule-authoring` and `rules-rule-obj-flow` before authoring; load assignment, view, SLA, and activity skills as needed. Use a top-level example matching the flow pattern. The flow identity is `pyFlowType`; `pyWorkClass` must match `pyClassName`. Verify all referenced rules and classes exist and that connector expressions match their target actions. Create on the confirmed branch, read back the flow, and run applicable tests without external side effects.
