
{  "UIRoot":[ {
    "name": "Connector name",
    "input_type": "required",
    "description": "Pega rule name for the REST Connector."
  },
  {
    "name": "Connector description",
    "input_type": "required",
    "description": "One-sentence description of the connector."
  },
  {
    "name": "HTTP method",
    "input_type": "required",
    "allowed_values": "GET, POST, PUT, PATCH, DELETE"
  },
  {
    "name": "Endpoint URL",
    "input_type": "required",
    "description": "Full HTTPS endpoint URL, including its path. If the URL is supplied as separate components, collect Base URL and Endpoint path instead."
  },
  {
    "name": "URL sourcing strategy",
    "input_type": "required",
    "allowed_values": "Direct, Setting-based"
  },
  {
    "name": "Application Setting reference",
    "input_type": "required",
    "condition": "Required when URL sourcing is Setting-based.",
    "validation": "Use the exact existing reference in RulesetName!settingName format; do not substitute a placeholder URL."
  },
  {
    "name": "Authentication type",
    "input_type": "required",
    "allowed_values": "None, Basic, OAuth 2.0, Token, Certificate, Setting-based"
  },
  {
    "name": "Request JSON sample",
    "input_type": "required",
    "description": "Full representative request body.",
    "required_when": "Methods with a JSON request body; include when request properties or mappings are needed.",
    "validation": "Must parse as JSON."
  },
  {
    "name": "Response JSON sample",
    "input_type": "required",
    "description": "Full representative successful response body.",
    "validation": "Must parse as JSON."
  },
  {
    "name": "Applies-to class",
    "input_type": "required",
    "description": "Class for the connector and integration rules.",
    "validation": "Prefer a class verified in AppContext.md; ask for another class only if necessary and verify that class in Pega before authoring."
  },
  {
    "name": "Request Data Transform name",
    "input_type": "required"
  },
  {
    "name": "Response Data Transform name",
    "input_type": "required"
  },
  {
    "name": "Data Page name",
    "input_type": "required",
    "validation": "Must start with D_."
  },
  {
    "name": "Data Page structure",
    "input_type": "required",
    "allowed_values": "Page, List",
    "description": "Page for one record or List for a collection."
  },
  {
    "name": "Data Page scope",
    "input_type": "required",
    "allowed_values": "Thread, Requestor, Node"
  },
  {
    "name": "Data Page reload policy",
    "input_type": "required",
    "allowed_values": "Do not reload, Reload once per interaction, Always reload"
  },
  {
    "name": "Base URL",
    "input_type": "optional",
    "condition": "Collect when the endpoint is supplied as separate URL components.",
    "validation": "HTTPS only."
  },
  {
    "name": "Endpoint path",
    "input_type": "optional",
    "condition": "Collect when the endpoint is supplied as separate URL components.",
    "example": "/reports/{reportId}"
  },
  {
    "name": "Application Setting reference",
    "input_type": "optional",
    "condition": "Required only when URL sourcing is Setting-based.",
    "validation": "Use the exact existing reference, e.g. RulesetName!settingName."
  },
  {
    "name": "Authentication profile reference",
    "input_type": "optional",
    "condition": "Required when the selected authentication configuration uses an existing profile or setting.",
    "description": "Collect its reference/name only; never collect secret credentials."
  },
  {
    "name": "Request Data Transform source page",
    "input_type": "optional",
    "description": "Clipboard page providing request values.",
    "default": "pyWorkPage only when appropriate for the selected applies-to class."
  },
  {
    "name": "Response Data Transform target page",
    "input_type": "optional",
    "description": "Clipboard page receiving response values.",
    "default": "pyWorkPage only when appropriate for the selected applies-to class."
  },
  {
    "name": "Request transform rules / conditions",
    "input_type": "optional",
    "description": "Optional conditions, formatting, or custom request mapping behavior.",
    "default": "none"
  },
  {
    "name": "Response transform rules / conditions",
    "input_type": "optional",
    "description": "Optional response handling or custom mapping behavior.",
    "default": "none"
  },
  {
    "name": "Data Page parameters",
    "input_type": "optional",
    "description": "Optional list of parameter name, type, direction, required/optional status, and source mapping. Include any runtime values needed by the request or dynamic URL."
  },
  {
    "name": "Timeout",
    "input_type": "optional",
    "description": "Optional response timeout in seconds.",
    "default": "Use the platform default when omitted."
  },
  {
    "name": "TLS / truststore",
    "input_type": "optional",
    "description": "Ask whether a truststore is required; collect its name only when Yes."
  },
  {
    "name": "Pagination",
    "input_type": "optional",
    "description": "Ask whether pagination is needed; collect the strategy when Yes."
  },
  {
    "name": "HTTP error handling",
    "input_type": "optional",
    "description": "Optional expected handling for HTTP 4xx/5xx responses.",
    "default": "Platform behavior when omitted."
  },
  {
    "name": "Invoking flow and step",
    "input_type": "optional",
    "description": "Optional flow name and step name if the Data Page will be invoked by a specific flow step."
  }
]}


