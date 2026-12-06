# REST Connector User Input Form

Fill in the required fields. Complete conditional fields when their stated conditions apply. Leave other optional fields blank if they are not needed. Do not enter passwords, tokens, private keys, or other secret credentials.

## Required inputs

### Connector

**Connector name**  
Pega rule name for the REST Connector.

Value: `____________________________`

**Connector description**  
One-sentence description of the connector.

Value: `____________________________`

**HTTP method**  
Choose one: `GET`, `POST`, `PUT`, `PATCH`, `DELETE`.

Value: `____________________________`

**Endpoint URL**  
Full HTTPS endpoint URL, including its path. If supplying the URL as separate components, fill in Base URL and Endpoint path in Optional or conditional inputs instead.

Value: `____________________________`

**URL sourcing strategy**  
Choose one: `Direct`, `Setting-based`.

Value: `____________________________`

**Application Setting reference**  
Required when URL sourcing is `Setting-based`. Enter the exact existing `RulesetName!settingName` reference; do not use a placeholder URL.

Value: `____________________________`

**Authentication type**  
Choose one: `None`, `Basic`, `OAuth 2.0`, `Token`, `Certificate`, `Setting-based`.

Value: `____________________________`

**Request JSON sample**  
Required for methods with a JSON request body, and when request properties or mappings are needed. The sample must parse as JSON.

```json
[Paste the representative request JSON here]
```

**Response JSON sample**  
Full representative successful response body. The sample must parse as JSON.

```json
[Paste the successful response JSON here]
```

### Rule and data page details

**Applies-to class**  
Prefer a class verified in `AppContext.md`. If another class is needed, it must be verified in Pega before authoring.

Value: `____________________________`

**Request Data Transform name**

Value: `____________________________`

**Response Data Transform name**

Value: `____________________________`

**Data Page name**  
Must start with `D_`.

Value: `____________________________`

**Data Page structure**  
Choose `Page` for one record or `List` for a collection.

Value: `____________________________`

**Data Page scope**  
Choose one: `Thread`, `Requestor`, `Node`.

Value: `____________________________`

**Data Page reload policy**  
Choose one: `Do not reload`, `Reload once per interaction`, `Always reload`.

Value: `____________________________`

## Optional or conditional inputs

### URL and authentication

**Base URL**  
Complete when supplying the endpoint as separate URL components. HTTPS only.

Value: `____________________________`

**Endpoint path**  
Complete when supplying the endpoint as separate URL components. Example: `/reports/{reportId}`.

Value: `____________________________`

**Application Setting reference (conditional)**  
This is the same reference requested above. It applies only when URL sourcing is `Setting-based`; use the exact existing `RulesetName!settingName` reference.

Value: `____________________________`

**Authentication profile reference**  
Required when the selected authentication configuration uses an existing profile or setting. Enter its reference/name only; never enter secret credentials.

Value: `____________________________`

### Data Transform settings

**Request Data Transform source page**  
Clipboard page providing request values. Default to `pyWorkPage` only when appropriate for the selected applies-to class.

Value: `____________________________`

**Response Data Transform target page**  
Clipboard page receiving response values. Default to `pyWorkPage` only when appropriate for the selected applies-to class.

Value: `____________________________`

**Request transform rules / conditions**  
Optional conditions, formatting, or custom request mapping behavior. Default: `none`.

Value:
```text
[Enter rules or conditions, or leave blank for none]
```

**Response transform rules / conditions**  
Optional response handling or custom mapping behavior. Default: `none`.

Value:
```text
[Enter rules or conditions, or leave blank for none]
```

### Data Page parameters

**Data Page parameters**  
Optional repeatable list. For each parameter, provide its name, type, direction, required/optional status, and source mapping. Include runtime values needed by the request or dynamic URL.

```text
Parameter 1:
  Name:
  Type:
  Direction:
  Required or optional:
  Source mapping:

Add more parameters as needed.
```

### Runtime and operational settings

**Timeout**  
Optional response timeout in seconds. Leave blank to use the platform default.

Value: `____________________________`

**TLS / truststore**  
Is a truststore required? If yes, provide its name.

Required: `Yes / No`  
Truststore name (if required): `____________________________`

**Pagination**  
Is pagination needed? If yes, describe the strategy.

Required: `Yes / No`  
Strategy (if needed):
```text
[Describe the pagination strategy]
```

**HTTP error handling**  
Optional expected handling for HTTP 4xx/5xx responses. Leave blank to use platform behavior.

Value:
```text
[Describe expected handling, or leave blank for platform behavior]
```

**Invoking flow and step**  
Optional. Provide the flow and step if a specific flow step will invoke the Data Page.

Flow: `____________________________`  
Step: `____________________________`
