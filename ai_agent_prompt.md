# AI Agent Build Prompt — `Rule-AI-Agent`

## Mandatory fresh branch setup

- When Branching: auto-derived - The actual branch name will be derived automatically during execution, based on the rule type, user-provided values, and relevant build context. and set the branch name to NEW_BRANCH_ID, and do not ask for NEW_BRANCH_ID.
- When is NOT Branching: auto-derived use the NEW_BRANCH_NAME for NEW_BRANCH_ID.
- Follow `methodology-rule-authoring` and the platform's branch-management workflow (including `D_pxCreateBranchAndAddToTopApplication` where available). Validate the ID and confirm the new branch is attached to the target application before authoring.
- Use the returned `branchID` for every rule creation, update, copy, and dependency write in this build. Never write to a base ruleset or fall back to an existing branch if branch creation fails.
- If branch creation cannot be completed, stop and report the blocker before making any rule changes.
Use [`AppContext.md`](AppContext.md) as the source of truth for the target application. Confirm the active application through Pega, then create and use a fresh branch for this build as described below.

## Goal

Create a Pega AI Agent for the specified purpose. This rule type requires Pega Infinity 25+ (08-25-01 or later); verify availability in the target environment before authoring.


## User Input

### Required inputs
- Agent name / purpose (`pyPurpose`): [AGENT_NAME]
- Label: [LABEL]
- Description and intended use: [DESCRIPTION_AND_USE]
- Applies-to class (`pyClassName`): [APPLIES_TO_CLASS]
- Agent scope (`Other`, `Application`, `CaseType`, or `Data`): [AGENT_SCOPE]
- System prompt: [SYSTEM_PROMPT]
- Guardrails / restrictions: [GUARDRAILS]
- Response style: [RESPONSE_STYLE]

### Optional or conditional inputs
- Example queries and expected instructions, if needed: [EXAMPLES_OR_NONE]
- Preferred model, if any (select only from models available in the target environment): [PREFERRED_MODEL_OR_DEFAULT]
- Tools to configure: [TOOL_TYPES_OR_NONE]
- Data pages proposed as always-available context (`pzAIDataSources`): [DATA_PAGES_OR_NONE]
- Case type tools to configure, if any: [CASE_TYPES_OR_NONE]
- External agent or MCP connections, if any: [CONNECTIONS_OR_NONE]

## Agent instructions

1. Load `methodology-rule-authoring` and `rules-rule-ai-agent`; load other relevant rule skills for any tools or dependencies being created.
2. Confirm application, class, scope, purpose, and Rule-AI-Agent availability; create the fresh branch before authoring.
3. Before setting model configuration, run `D_pxAIModelsForCoachOrAgent` and select a live model row. Use the default row when no preference is supplied. Copy model metadata from the live result; do not hardcode model catalog values. Warn the user before proceeding if the selected model is marked for deprecation.
4. Before creating the agent, ask whether the user wants to configure tools and present the available tool types: Automation, Flow action, Data page, Buddy, Section, Agent, Case type, External agent, and MCP. Resolve the user's choices; do not assume.
5. For each proposed data page, ask whether it should be preloaded as always-available `pzAIDataSources` context or retrieved on demand through a knowledge tool. Explain the token/context tradeoff, ask for explicit confirmation, and do not configure the same page both ways unless the user explicitly accepts that tradeoff.
6. Verify that referenced tools, data pages, case types, external agents, and MCP connections exist and are accessible. Create dependencies first only when requested and supported. Use a top-level example from the AI Agent skill as the payload template.
7. Create the rule using branch-scoped authoring, read it back with `get-rule(detail="full")`, and verify its class, purpose, model, tools, and data sources.
8. Report the rule key and any unconfigured tools or data sources.
