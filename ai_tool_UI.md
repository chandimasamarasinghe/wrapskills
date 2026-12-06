[
  {
    "name": "Tool name / purpose (`pyPurpose`)",
    "input_type": "required",
    "description": "Tool name / purpose (`pyPurpose`)",
    "placeholder": "[TOOL_NAME]"
  },
  {
    "name": "Label",
    "input_type": "required",
    "description": "Label",
    "placeholder": "[LABEL]"
  },
  {
    "name": "Applies-to class",
    "input_type": "required",
    "description": "Applies-to class",
    "placeholder": "[APPLIES_TO_CLASS]"
  },
  {
    "name": "Intent description (purpose, when to use, inputs, and output)",
    "input_type": "required",
    "description": "Intent description (purpose, when to use, inputs, and output)",
    "placeholder": "[INTENT_DESCRIPTION]"
  },
  {
    "name": "Backing category (choose one)",
    "input_type": "required",
    "description": "Backing category (choose one)",
    "placeholder": "[AGENT-BACKED | ACTIVITY-BACKED | BUDDY-BACKED | CASE-TYPE-BACKED | DATA-PAGE-BACKED | FLOW-ACTION-BACKED | SECTION-BACKED]"
  },
  {
    "name": "Backing rule or resource name",
    "input_type": "required",
    "description": "Backing rule or resource name",
    "placeholder": "[BACKING_RULE_NAME]"
  },
  {
    "name": "Result retention policy (`ALWAYS_RETAIN`, `RETAIN_UNTIL_ACTIONED`, or `EPHEMERAL`)",
    "input_type": "required",
    "description": "Result retention policy (`ALWAYS_RETAIN`, `RETAIN_UNTIL_ACTIONED`, or `EPHEMERAL`)",
    "placeholder": "[RETENTION_POLICY]"
  },
  {
    "name": "Backing class, if the selected category requires one",
    "input_type": "optional",
    "description": "Backing class, if the selected category requires one",
    "placeholder": "[BACKING_CLASS_OR_NOT_APPLICABLE]"
  },
  {
    "name": "Browse/scoping class, if required by the environment",
    "input_type": "optional",
    "description": "Browse/scoping class, if required by the environment",
    "placeholder": "[BROWSE_CLASS_OR_NONE]"
  },
  {
    "name": "Ask for user confirmation before execution (`true`/`false`), if applicable",
    "input_type": "optional",
    "description": "Ask for user confirmation before execution (`true`/`false`), if applicable",
    "placeholder": "[ASK_CONFIRMATION_OR_NOT_APPLICABLE]"
  },
  {
    "name": "Confirmation message, required only when confirmation is enabled",
    "input_type": "optional",
    "description": "Confirmation message, required only when confirmation is enabled",
    "placeholder": "[CONFIRMATION_MESSAGE_OR_NOT_APPLICABLE]"
  },
  {
    "name": "Tool input parameters (repeat name, required/optional, and source mapping)",
    "input_type": "optional",
    "description": "Tool input parameters (repeat name, required/optional, and source mapping)",
    "placeholder": "[PARAMETERS_OR_NONE]"
  },
  {
    "name": "Buddy type (`Internal` or `External`), only for Buddy-backed tools",
    "input_type": "optional",
    "description": "Buddy type (`Internal` or `External`), only for Buddy-backed tools",
    "placeholder": "[BUDDY_TYPE_OR_NOT_APPLICABLE]"
  }
]