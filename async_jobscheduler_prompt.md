# Job Scheduler Build Prompt — `Rule-Async-JobScheduler`

## Mandatory fresh branch setup

- When Branching: auto-derived - The actual branch name will be derived automatically during execution, based on the rule type, user-provided values, and relevant build context. and set the branch name to NEW_BRANCH_ID, and do not ask for NEW_BRANCH_ID.
- When is NOT Branching: auto-derived use the NEW_BRANCH_NAME for NEW_BRANCH_ID.
- Follow `methodology-rule-authoring` and the platform's branch-management workflow (including `D_pxCreateBranchAndAddToTopApplication` where available). Validate the ID and confirm the new branch is attached to the target application before authoring.
- Use the returned `branchID` for every rule creation, update, copy, and dependency write in this build. Never write to a base ruleset or fall back to an existing branch if branch creation fails.
- If branch creation cannot be completed, stop and report the blocker before making any rule changes.
Use [`AppContext.md`](AppContext.md) as the source of truth for the target application. Confirm the active application through Pega, then create and use a fresh branch for this build as described below.

## Goal

Create a Job Scheduler for a recurring or startup task. Use a Queue Processor for event-driven work; clarify ambiguous requests before selecting a design.


## User Input

### Required inputs
- Scheduler name / purpose (`pyPurpose`): [SCHEDULER_NAME]
- Label and description: [LABEL_AND_DESCRIPTION]
- Applies-to class: [APPLIES_TO_CLASS]
- Activity name and activity applies-to class: [ACTIVITY_NAME_AND_CLASS]
- Schedule type / frequency (`Daily`, `Weekly`, `Monthly`, `Startup`, or other supported option): [SCHEDULE_TYPE]
- Start time in local wall-clock time (`HHmmss`): [LOCAL_START_TIME]
- Time zone name for that local time: [TIME_ZONE]
- Scheduler scope / node selection: [SCOPE_AND_NODE_TYPES]
- For high-volume batches, expected volume and whether parallel per-item processing is needed: [VOLUME_AND_PARALLELISM]
- Enabled state: [ENABLED_OR_DISABLED]

### Optional or conditional inputs
- Parameters or processing constraints: [PARAMETERS_AND_CONSTRAINTS_OR_NONE]
- Does this work process items that are queued or waiting? If yes, explain how items enter the queue: [QUEUE_BEHAVIOR_OR_NO]

## Agent instructions

1. Load `methodology-rule-authoring` and `rules-rule-async-jobscheduler`; load `rules-rule-async-queueprocessor` as well if the requested design involves queued work.
2. Confirm the application, purpose, schedule, scope, and activity; create the fresh branch before authoring. Verify that the referenced activity exists on the stated class before creating the scheduler.
3. If the request concerns items in a queue or a background job and queue behavior is ambiguous, ask whether items are event-pushed or wait for a scheduled sweep. Use Queue Processor for event-pushed work; use a Job Scheduler + Queue Processor hybrid for scheduled sweeps. Do not author until clarified.
4. If the schedule is specified in a time zone, send the entered start time as local wall-clock time; do not pre-convert it to UTC.
5. Use the closest top-level example from the Job Scheduler skill and follow its exact payload structure. Create the rule with branch-scoped authoring, then read it back with `get-rule(detail="full")`.
6. Verify purpose, activity class/name, schedule, local time/time zone, and scope. Report the rule key and any dependencies.
