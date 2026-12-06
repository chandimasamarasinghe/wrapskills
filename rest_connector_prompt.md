# REST Connector Build Prompt — EVAF Application

## Mandatory fresh branch setup



- When Branching: auto-derived  - The actual branch name will be derived automatically during execution, based on the rule type, user-provided values, and relevant build context. and set the branch name to NEW_BRANCH_ID, and do not ask for NEW_BRANCH_ID.

- When is NOT Branching: auto-derived  use the NEW_BRANCH_NAME for NEW_BRANCH_ID.
  
  

- Follow `methodology-rule-authoring` and the platform's branch-management workflow (including `D_pxCreateBranchAndAddToTopApplication` where available). Validate the ID and confirm the new branch is attached to the target application before authoring.

- Use the returned `branchID` for every rule creation, update, copy, and dependency write in this build. Never write to a base ruleset or fall back to an existing branch if branch creation fails.

- If branch creation cannot be completed, stop and report the blocker before making any rule changes.
  
  > **Instructions:** Fill in every `[PLACEHOLDER]` token before handing this prompt to a build-mode agent. Do **not** modify the sections marked "agent instruction — do not modify".

---

## Application Context (pre-filled — do not change)

See [AppContext.md](AppContext.md) for the shared application, case type, branch, and reference connector context. Treat that file as the source of truth; do not duplicate or modify its values in this prompt.

---

## Goal

Build a REST Connector with dynamically created Properties, a Data Page, a Request Data Transform, and a Response Data Transform in the EVAF Pega application.

All property names and mappings **must** be derived by parsing the provided JSON samples — do **not** hardcode field names.

## User Input

Collect the inputs below before authoring. This section defines the fields for the user-input form. Use `AppContext.md` as the source of truth for the application and available classes; do not ask the user to re-enter verified application context. Do not request or collect passwords, tokens, private keys, or other credentials.

### Required inputs

| Form field                   | Input type            | Description / validation                                                                                                                                                           |
| ---------------------------- | --------------------- | ---------------------------------------------------------------------------------------------------------------------------------------------------------------------------------- |
| Connector name               | Text                  | Pega rule name for the REST Connector.                                                                                                                                             |
| Connector description        | Text                  | One-sentence description of the connector.                                                                                                                                         |
| HTTP method                  | Single select         | `GET`, `POST`, `PUT`, `PATCH`, or `DELETE`.                                                                                                                                        |
| Endpoint URL                 | URL                   | Full HTTPS endpoint URL, including its path. If the URL is supplied as separate components, collect Base URL and Endpoint path instead.                                            |
| URL sourcing strategy        | Single select         | `Direct` or `Setting-based`. For `Setting-based`, also collect the existing Application Setting reference (`RulesetName!settingName`); do not substitute a placeholder URL.        |
| Authentication type          | Single select         | `None`, `Basic`, `OAuth 2.0`, `Token`, `Certificate`, or `Setting-based`.                                                                                                          |
| Request JSON sample          | JSON text             | Full representative request body. Required for methods with a JSON request body; include it when request properties or mappings are needed. Validate that it parses as JSON.       |
| Response JSON sample         | JSON text             | Full representative successful response body. Validate that it parses as JSON.                                                                                                     |
| Applies-to class             | Single select or text | Class for the connector and integration rules. Prefer a class verified in `AppContext.md`; ask for another class only if necessary and verify that class in Pega before authoring. |
| Request Data Transform name  | Text                  | Name for the request mapping Data Transform.                                                                                                                                       |
| Response Data Transform name | Text                  | Name for the response mapping Data Transform.                                                                                                                                      |
| Data Page name               | Text                  | Name for the Data Page; must start with `D_`.                                                                                                                                      |
| Data Page structure          | Single select         | `Page` for one record or `List` for a collection.                                                                                                                                  |
| Data Page scope              | Single select         | `Thread`, `Requestor`, or `Node`.                                                                                                                                                  |
| Data Page reload policy      | Single select         | `Do not reload`, `Reload once per interaction`, or `Always reload`.                                                                                                                |

### Optional or conditional inputs

| Form field                            | Input type                | When to collect / default                                                                                                                                        |
| ------------------------------------- | ------------------------- | ---------------------------------------------------------------------------------------------------------------------------------------------------------------- |
| Base URL                              | URL                       | Collect when the endpoint is supplied as separate URL components; HTTPS only.                                                                                    |
| Endpoint path                         | Text                      | Collect when the endpoint is supplied as separate URL components, e.g. `/reports/{reportId}`.                                                                    |
| Application Setting reference         | Text                      | Required only when URL sourcing is `Setting-based`; use the exact existing reference, e.g. `RulesetName!settingName`.                                            |
| Authentication profile reference      | Text                      | Required when the selected authentication configuration uses an existing profile or setting. Collect its reference/name only, never its secret credentials.      |
| Request Data Transform source page    | Text                      | Clipboard page providing request values; default `pyWorkPage` only when that page is appropriate for the selected applies-to class.                              |
| Response Data Transform target page   | Text                      | Clipboard page receiving response values; default `pyWorkPage` only when appropriate for the selected applies-to class.                                          |
| Request transform rules / conditions  | Multiline text            | Optional conditions, formatting, or custom request mapping behavior; default `none`.                                                                             |
| Response transform rules / conditions | Multiline text            | Optional response handling or custom mapping behavior; default `none`.                                                                                           |
| Data Page parameters                  | Repeatable fields         | Optional list of parameter name, type, direction, required/optional status, and source mapping. Include any runtime values needed by the request or dynamic URL. |
| Timeout                               | Number                    | Optional response timeout in seconds; use the platform default when omitted.                                                                                     |
| TLS / truststore                      | Yes/No and text           | Ask whether a truststore is required; collect its name only when Yes.                                                                                            |
| Pagination                            | Yes/No and multiline text | Ask whether pagination is needed; collect the strategy when Yes.                                                                                                 |
| HTTP error handling                   | Multiline text            | Optional expected handling for HTTP 4xx/5xx responses; default to platform behavior when omitted.                                                                |
| Invoking flow and step                | Text                      | Optional flow name and step name if the Data Page will be invoked by a specific flow step.                                                                       |

## JSON Payload Samples (REQUIRED — paste your actual JSON here)

### Request JSON Sample

```json
[REQUEST_JSON_SAMPLE]
```

> Paste the full JSON body the API expects. The agent will parse every field and create a corresponding Pega property.

### Response JSON Sample

```json
[RESPONSE_JSON_SAMPLE]
```

> Paste the full JSON body the API returns on success. The agent will parse every field and create a corresponding Pega property.

---

## JSON → Pega Property Derivation Rules (agent instruction — do not modify)

The agent MUST apply the following rules when deriving properties from the JSON samples above:

| JSON characteristic                       | Pega property type                                                                        | Notes                                                   |
| ----------------------------------------- | ----------------------------------------------------------------------------------------- | ------------------------------------------------------- |
| `string` value                            | `Rule-Obj-Property` type `Text`                                                           |                                                         |
| `number` (integer) value                  | `Rule-Obj-Property` type `Integer`                                                        |                                                         |
| `number` (decimal) value                  | `Rule-Obj-Property` type `Decimal`                                                        |                                                         |
| `boolean` value                           | `Rule-Obj-Property` type `TrueFalse`                                                      |                                                         |
| `string` value matching `YYYY-MM-DD`      | `Rule-Obj-Property` type `Date`                                                           |                                                         |
| `string` value matching ISO-8601 datetime | `Rule-Obj-Property` type `DateTime`                                                       |                                                         |
| Nested JSON object `{}`                   | `Rule-Obj-Property` type `Page` with new embedded class `[APPLIES_TO_CLASS]-[ObjectName]` | Recurse into object; create properties on the new class |
| JSON array of objects `[{}]`              | `Rule-Obj-Property` type `Page List` referencing the embedded class                       | Create a child class for the array item                 |
| JSON array of primitives `["a","b"]`      | `Rule-Obj-Property` type `Value List`                                                     |                                                         |

**Naming convention:**

- Convert camelCase or snake_case JSON keys to PascalCase Pega property names (e.g. `victimName` → `VictimName`, `agency_code` → `AgencyCode`).
- No `py`/`px`/`pz` prefix — these are customer-authored properties.
- Nested object class pattern: `[APPLIES_TO_CLASS]-[ParentObjectName]` (e.g. `WFB-EVAF-Data-APSReportAddress`).

---

## Artifact 1 — REST Connector

| Field                           | Value                                                                                                    |
| ------------------------------- | -------------------------------------------------------------------------------------------------------- |
| **Connector name**              | `[CONNECTOR_NAME]` — e.g. `APSReportSubmit`                                                              |
| **Short description**           | `[DESCRIPTION]` — one sentence describing what this connector does                                       |
| **HTTP method**                 | `[GET \| POST \| PUT \| PATCH \| DELETE]`                                                                |
| **Base URL**                    | `[BASE_URL]` — e.g. `https://api.aps.state.gov/v1`                                                       |
| **Endpoint path**               | `[ENDPOINT_PATH]` — e.g. `/reports/{reportId}`                                                           |
| **URL sourcing strategy**       | `[DIRECT \| SETTING-based]` — use SETTING-based if the URL must vary per environment                     |
| **Authentication type**         | `[None \| Basic \| OAuth 2.0 \| Token \| Certificate \| SETTING-based]`                                  |
| **Authentication profile name** | `[AUTH_PROFILE_NAME]` — required unless None                                                             |
| **Content-Type**                | `application/json` (fixed — both request and response are JSON)                                          |
| **Request template**            | Derived from parsed `[REQUEST_JSON_SAMPLE]` — agent builds JSON body template from Artifact 0 properties |
| **Response mapping**            | Derived from parsed `[RESPONSE_JSON_SAMPLE]` — agent maps each JSON key to Artifact 0 properties         |

---

## Artifact 2 — Request Data Transform

The Request Data Transform populates the connector's input page before the REST call is made.

**All field names must come from the parsed `[REQUEST_JSON_SAMPLE]`.**

| Field                   | Value                                                  |
| ----------------------- | ------------------------------------------------------ |
| **Data Transform name** | `[REQUEST_DT_NAME]` — e.g. `MapAPSReportSubmitRequest` |
| **Applies-to class**    | `WFB-EVAF-Data` (or override below)                    |
| **Source page**         | `[SOURCE_PAGE]` — e.g. `pyWorkPage`                    |
| **Target page**         | The connector's request parameter page                 |

**Field mappings — source → request property:**

For each scalar field in `[REQUEST_JSON_SAMPLE]`, generate a `Set` row mapping the source clipboard property (PascalCase) to the corresponding request page property. For nested objects, generate a `Set` row targeting the embedded page.

**Transform rules / conditions (if any):**

```
[REQUEST_TRANSFORM_RULES]
```

Example:

- Only include perpetrator block when `.HasKnownPerpetrator` is true
- Format any date field as ISO-8601 string before mapping

---

## Artifact 3 — Response Data Transform

The Response Data Transform maps the API response page back onto the clipboard after a successful call.

**All field names must come from the parsed `[RESPONSE_JSON_SAMPLE]`.**

| Field                   | Value                                                    |
| ----------------------- | -------------------------------------------------------- |
| **Data Transform name** | `[RESPONSE_DT_NAME]` — e.g. `MapAPSReportSubmitResponse` |
| **Applies-to class**    | `WFB-EVAF-Data` (or override below)                      |
| **Source page**         | The connector's response page                            |
| **Target page**         | `[TARGET_PAGE]` — e.g. `pyWorkPage`                      |

**Field mappings — response property → clipboard:**

For each scalar field in `[RESPONSE_JSON_SAMPLE]`, generate a `Set` row mapping the response page property to the corresponding clipboard property (PascalCase). For nested objects, generate embedded page mappings.

**Transform rules / conditions (if any):**

```
[RESPONSE_TRANSFORM_RULES]
```

Example:

- If ResponsePage.status = "ACCEPTED", set `.FilingOutcome = "Filed"`
- If ResponsePage.status = "REJECTED", set `.FilingOutcome = "Rejected"` and populate `.RejectionReason`

---

## Artifact 4 — Data Page

The Data Page exposes the connector result to flows, views, and activities.

| Field                       | Value                                                                                |
| --------------------------- | ------------------------------------------------------------------------------------ |
| **Data Page name**          | `[DATA_PAGE_NAME]` — e.g. `D_APSReportSubmitResult`                                  |
| **Applies-to class**        | `WFB-EVAF-Data` (or override below)                                                  |
| **Page / List**             | `[Page \| List]` — Page for single-record responses, List for collections            |
| **Data source type**        | `REST Connector`                                                                     |
| **Connector reference**     | `[CONNECTOR_NAME]` (Artifact 1)                                                      |
| **Request Data Transform**  | `[REQUEST_DT_NAME]` (Artifact 2)                                                     |
| **Response Data Transform** | `[RESPONSE_DT_NAME]` (Artifact 3)                                                    |
| **Scope**                   | `[Thread \| Requestor \| Node]` — Thread for case-scoped, Requestor for session-wide |
| **Reload policy**           | `[Do not reload \| Reload once per interaction \| Always reload]`                    |

**Data Page parameters (runtime inputs passed to the request DT):**

```
[DATA_PAGE_PARAMETERS]
```

Example:

- Parameter name: CaseID → used in request DT to populate reportId path param
- Parameter name: StateCode → used in request DT to select the correct agency endpoint

---

## Additional Requirements (optional — delete any that do not apply)

- [ ] **Timeout (seconds):** `[TIMEOUT_VALUE]`
- [ ] **TLS/truststore required:** `[Yes \| No]` — if Yes, truststore name: `[TRUSTSTORE_NAME]`
- [ ] **Pagination:** `[Yes \| No]` — if Yes, describe strategy
- [ ] **Error handling:** `[Describe how HTTP 4xx/5xx errors should be handled]`
- [ ] **Flow step that invokes the Data Page:** `[FLOW_NAME and STEP_NAME]`

---

## Execution Instructions for the Agent (agent instruction — do not modify)

Author the artifacts in **strict dependency order**.
Do not begin a later artifact until all prior ones are saved and verified in the branch.

1. **Load skills first** — load `rules-rule-connect-rest`, `rules-rule-obj-property`, `rules-rule-obj-model`, `rules-rule-declare-pages`, and `methodology-rule-authoring` before writing any rule.
2. **Branch** — use the fresh branch created in the mandatory branch setup section for **all** rule writes. Do not reuse any existing branch.
3. **Parse JSON samples** — before creating any rule, fully parse both JSON samples. Build a complete field inventory using the JSON → Pega Property Derivation Rules table above. Identify all scalar fields, nested objects, and arrays. For nested objects, identify new embedded classes that need to be created first.
4. **Application Setting (conditional)** — if URL sourcing is SETTING-based, create a `Rule-Admin-System-Settings` record for the base URL before the connector.
5. **Artifact 0 — Properties and Classes** *(prerequisite for all other artifacts)*
   - For each new embedded class identified during JSON parsing, create a `Rule-Obj-Class` record named `[APPLIES_TO_CLASS]-[ObjectName]` before creating properties on it.
   - For every field in both JSON samples (combined, deduplicated), create a `Rule-Obj-Property` on the appropriate class using the derived PascalCase name, type, and mode from the derivation rules.
   - Create request-side properties on the class backing the connector request page.
   - Create response-side properties on the class backing the connector response page.
   - Do **not** proceed to Artifact 1 until all properties and classes are saved.
6. **Artifact 1 — REST Connector** — create `Rule-Connect-REST` on class `[APPLIES_TO_CLASS]`, named `[CONNECTOR_NAME]`. Set HTTP method, URL/path, auth, Content-Type to `application/json`. Build the JSON request body template from Artifact 0 request properties. Configure response mapping from Artifact 0 response properties.
7. **Artifact 2 — Request Data Transform** — create `Rule-Obj-Model` named `[REQUEST_DT_NAME]` on class `[APPLIES_TO_CLASS]`. Generate a `Set` row for each field from `[REQUEST_JSON_SAMPLE]`, mapping source clipboard properties to connector request page properties. Apply conditional transform rules if specified.
8. **Artifact 3 — Response Data Transform** — create `Rule-Obj-Model` named `[RESPONSE_DT_NAME]` on class `[APPLIES_TO_CLASS]`. Generate a `Set` row for each field from `[RESPONSE_JSON_SAMPLE]`, mapping response page properties to target clipboard page properties. Apply conditional transform rules if specified.
9. **Artifact 4 — Data Page** — create `Rule-Declare-Pages` named `[DATA_PAGE_NAME]` on class `[APPLIES_TO_CLASS]`. Set data source to the REST Connector from step 6. Reference the request DT from step 7 and response DT from step 8. Configure scope, reload policy, and all listed parameters.
10. **Verify** — after all artifacts are saved, confirm:
    - Every `pzInsKey` (properties, connector, both DTs, data page) appears in the newly created branch identified by the returned `branchID`.
    - The Data Page correctly references the connector and both Data Transforms.
    - The number of properties created matches the total unique fields across both JSON samples.
11. **Report** — return the complete list of `pzInsKey` values for all created rules, grouped by artifact type, as the final output.
