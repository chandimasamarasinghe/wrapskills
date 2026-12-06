# Dataset Build Prompt — `Rule-Decision-DataSet`

## Mandatory fresh branch setup

- When Branching: auto-derived - The actual branch name will be derived automatically during execution, based on the rule type, user-provided values, and relevant build context. and set the branch name to NEW_BRANCH_ID, and do not ask for NEW_BRANCH_ID.
- When is NOT Branching: auto-derived use the NEW_BRANCH_NAME for NEW_BRANCH_ID.
- Follow `methodology-rule-authoring` and the platform's branch-management workflow (including `D_pxCreateBranchAndAddToTopApplication` where available). Validate the ID and confirm the new branch is attached to the target application before authoring.
- Use the returned `branchID` for every rule creation, update, copy, and dependency write in this build. Never write to a base ruleset or fall back to an existing branch if branch creation fails.
- If branch creation cannot be completed, stop and report the blocker before making any rule changes.
Use [`AppContext.md`](AppContext.md) as the target application context. Creation is currently supported only for **Database Table** and **Snowflake** datasets; do not author Kafka, BigQuery, or File/S3 datasets.


## User Input

### Required inputs
- Dataset name / purpose: [DATASET_NAME]
- Label: [LABEL]
- Applies-to class: [CLASS_NAME]
- Dataset type (`Database Table` or `Snowflake`): [DATASET_TYPE]
- Table name and schema, or table-name setting: [TABLE_CONFIGURATION]
- Database table key properties, or Snowflake column mappings: [KEYS_AND_MAPPINGS]
- Data-flow transfer enabled (`true`/`false`): [TRANSFER_SETTING]
- Properties referenced in mappings/keys: [PROPERTY_INVENTORY]

### Optional or conditional inputs
- Select keys and resume keys, if needed: [SELECT_AND_RESUME_KEYS_OR_NONE]
- Partition key, if applicable: [PARTITION_KEY_OR_NONE]
- Snowflake connection instance, if applicable: [SNOWFLAKE_INSTANCE_OR_NOT_APPLICABLE]

## Agent instructions
Load `methodology-rule-authoring` and `rules-rule-decision-dataset`. Confirm the branch; ruleset and version are branch-derived unless the user explicitly requests an override. Verify the Snowflake instance exists when selected. For Snowflake, verify every mapped, select, resume, and partition property exists on the target class; create required properties first only when requested. Mapping references use dot notation, but property identity names must omit the leading dot. Use the matching Database Table or Snowflake example, create on the confirmed branch, and verify by reading the rule back. Never substitute an unsupported dataset type.
