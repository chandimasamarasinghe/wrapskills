# MCP Service Build Prompt — `Rule-Service-MCP`

## Mandatory fresh branch setup

- When Branching: auto-derived - The actual branch name will be derived automatically during execution, based on the rule type, user-provided values, and relevant build context. and set the branch name to NEW_BRANCH_ID, and do not ask for NEW_BRANCH_ID.
- When is NOT Branching: auto-derived use the NEW_BRANCH_NAME for NEW_BRANCH_ID.
- Follow `methodology-rule-authoring` and the platform's branch-management workflow (including `D_pxCreateBranchAndAddToTopApplication` where available). Validate the ID and confirm the new branch is attached to the target application before authoring.
- Use the returned `branchID` for every rule creation, update, copy, and dependency write in this build. Never write to a base ruleset or fall back to an existing branch if branch creation fails.
- If branch creation cannot be completed, stop and report the blocker before making any rule changes.
Use [`AppContext.md`](AppContext.md) as the target application context.


## User Input

### Required inputs
- Service name: [SERVICE_NAME]
- Service class (usually `@baseclass`): [SERVICE_CLASS]
- Label/description: [LABEL_AND_DESCRIPTION]
- MCP protocol version: [MCP_VERSION]
- Enable service: [ENABLED_STATE]

### Optional or conditional inputs
- Case-type tools requested: [CASE_TYPE_TOOLS_OR_NONE]
- Non-case-type tools requested: [NON_CASE_TYPE_TOOLS_OR_NONE]

## Agent instructions
Load `methodology-rule-authoring` and `rules-rule-service-mcp`. Before authoring, list available `Rule-AI-Tool` rules, read each candidate's full details, and present case-type and non-case-type tools in separate groups for explicit user selection. Do not invent tool purposes or categories. If no tools exist, stop and tell the user that tools must be created first; if the user declines every tool, confirm they intend an empty disabled stub. Set enabled state explicitly and keep case-type/non-case-type tools in their respective arrays. Create on the confirmed branch, read back, and verify references.
