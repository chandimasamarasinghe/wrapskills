# Queue Processor Build Prompt — `Rule-Async-QueueProcessor`

## Mandatory fresh branch setup

- When Branching: auto-derived - The actual branch name will be derived automatically during execution, based on the rule type, user-provided values, and relevant build context. and set the branch name to NEW_BRANCH_ID, and do not ask for NEW_BRANCH_ID.
- When is NOT Branching: auto-derived use the NEW_BRANCH_NAME for NEW_BRANCH_ID.
- Follow `methodology-rule-authoring` and the platform's branch-management workflow (including `D_pxCreateBranchAndAddToTopApplication` where available). Validate the ID and confirm the new branch is attached to the target application before authoring.
- Use the returned `branchID` for every rule creation, update, copy, and dependency write in this build. Never write to a base ruleset or fall back to an existing branch if branch creation fails.
- If branch creation cannot be completed, stop and report the blocker before making any rule changes.
Use [`AppContext.md`](AppContext.md) as the source of truth for the target application. Confirm the active application through Pega, then create and use a fresh branch for this build as described below.

## Goal

Create a Queue Processor for event-driven or deferred asynchronous work. Use a Job Scheduler for recurring schedule-driven tasks; clarify ambiguous queue/scheduler requests before selecting a design.


## User Input

### Required inputs
- Queue Processor name / purpose (`pyPurpose`): [QUEUE_PROCESSOR_NAME]
- Label and description: [LABEL_AND_DESCRIPTION]
- Processing Activity name and applies-to class: [PROCESSING_ACTIVITY_NAME_AND_CLASS]
- Processing mode (`Immediate` or `Delayed`): [PROCESSING_MODE]
- Event or business condition that queues each item: [QUEUE_TRIGGER]
- Data/item passed to processing: [ITEM_DATA_AND_PARAMETERS]
- Retry and failure handling requirements: [RETRY_AND_FAILURE_POLICY]

### Optional or conditional inputs
- Enqueue/dispatch Activity name and applies-to class, if applicable: [ENQUEUE_ACTIVITY_NAME_AND_CLASS_OR_NONE]
- Delay property or delay policy, required for delayed mode: [DELAY_CONFIGURATION_OR_NOT_APPLICABLE]
- Automatically optimize concurrency (`true` by default): [AUTO_TUNE_OR_DEFAULT]
- Fixed thread count per node, only if auto-tune is disabled: [THREAD_COUNT_OR_NOT_APPLICABLE]
- Use manual alert thresholds? If yes, supply both warning and interrupt thresholds: [MANUAL_THRESHOLDS_OR_NO]
- For a scheduled sweep, explain how items are identified and expected volume: [SWEEP_DETAILS_OR_NOT_APPLICABLE]

## Agent instructions

1. Load `methodology-rule-authoring` and `rules-rule-async-queueprocessor`. Load `rules-rule-obj-activity` and the enqueue/dispatch example if an Activity dependency must be created.
2. Confirm the application, purpose, processing mode, and trigger; create the fresh branch before authoring. Ask before proceeding if the request could mean either event-pushed work or a scheduled sweep.
3. Verify that the processing Activity exists and that its applies-to class matches `pyBaseClass`. Do not default the base class to `@baseclass`. If the activity is missing, stop and ask whether to create it first; author it before the Queue Processor only after the user agrees.
4. Confirm an enqueue/dispatch Activity exists or is being created if the design requires one. Do not assume the processing and enqueue activities are interchangeable.
5. Use the closest top-level example from the Queue Processor skill and follow its exact payload structure. Include manual alert thresholds only when explicitly requested, and then supply both thresholds. Do not set server-computed fields.
6. Create the rule with branch-scoped authoring, read it back with `get-rule(detail="full")`, and verify the activity, base class, processing mode, and concurrency settings.
7. Report the rule key, activity dependencies, and verification result.
