# Service Level Agreement Build Prompt — `Rule-Obj-ServiceLevel`

## Mandatory fresh branch setup

- When Branching: auto-derived - The actual branch name will be derived automatically during execution, based on the rule type, user-provided values, and relevant build context. and set the branch name to NEW_BRANCH_ID, and do not ask for NEW_BRANCH_ID.
- When is NOT Branching: auto-derived use the NEW_BRANCH_NAME for NEW_BRANCH_ID.
- Follow `methodology-rule-authoring` and the platform's branch-management workflow (including `D_pxCreateBranchAndAddToTopApplication` where available). Validate the ID and confirm the new branch is attached to the target application before authoring.
- Use the returned `branchID` for every rule creation, update, copy, and dependency write in this build. Never write to a base ruleset or fall back to an existing branch if branch creation fails.
- If branch creation cannot be completed, stop and report the blocker before making any rule changes.
Use [`AppContext.md`](AppContext.md) as the target application context.


## User Input

### Required inputs
- SLA name (PascalCase, ≤40 characters): [SLA_NAME]
- Applies-to class and assignment/stage: [CLASS_AND_TARGET]
- Start-time basis (`ASSIGNSTART` or `PROPERTY`): [START_BASIS]
- Goal, deadline, and late durations (days/hours/minutes/seconds): [TIMING_TIERS]
- Escalation actions for each tier: [ESCALATION_ACTIONS]
- Urgency increments / resulting urgency: [URGENCY_BEHAVIOR]
- Late-event repeat count: [MAX_LATE_EVENTS]

### Optional or conditional inputs
- DateTime properties required for PROPERTY mode: [DATETIME_PROPERTIES_OR_NONE]

## Agent instructions
Load `methodology-rule-authoring` and `rules-rule-obj-servicelevel`. Do not populate timing fields unless the user specified them. Verify referenced DateTime properties and escalation activities/When rules. Use `ASSIGNSTART` or `PROPERTY`, not deprecated `CASECREATE`/`STEPCREATE`. Ensure goal ≤ deadline ≤ late, with all tiers measured from the same start time. Confirm flow/case wiring requirements. Use the closest example, create on the confirmed branch, and read back the SLA.
