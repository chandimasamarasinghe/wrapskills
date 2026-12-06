# Fill in a form, not a prompt: building Pega rules from a menu in GitHub Copilot CLI

## The problem

GitHub Copilot CLI can build Pega rules from a typed request. In practice the first request is rarely complete. The AI has to ask follow-up questions about the class, the ruleset, the branch, the authentication, the JSON samples and the Data Page settings. Each answer can lead to another question. That makes the process:

- **Slow:** a lot of back-and-forth before any rule is created.
- **Inconsistent:** results depend on how well each developer writes the request.
- **Error-prone:** details that were never asked for get guessed or filled with defaults.

## The idea: wrap the Pega skills in menus and forms

I wrapped the Pega rule-building skills in a **menu-driven layer** for Copilot CLI. You no longer write a free-form request. Instead you:

1. Choose the application and access group from a list.
2. Choose a branching approach.
3. Choose the rule type from a numbered menu.
4. Fill in one form with every field that rule type needs.

The AI gets complete, structured input up front. It can then build the rules without a long series of checking questions.

## How it works

**Prerequisite:** Copilot CLI set up and connected to your Pega lab environment.

### Step 1: Set the context

```
cd C:\Users\<you>\wrapskills
copilot
> execute noplop.md
```

Copilot lists the available Pega applications and their access groups (for example, *Loan Processing Application (LoanPro 01.01.01) – LoanPro:Authors*). It saves the confirmed application details to `AppContext.md`. You then pick a branch option:

- Name a new branch automatically
- Pick an existing branch
- Type a new branch name

### Step 2: Start building

```
> execute startbuild.md
```

This shows a numbered menu of 36 build actions, including:

- REST Connector, Data Model, Data Page, Data Transform
- Case Type, Flow, Flow Action, Class, Property
- AI Agent, AI Tool, Generative AI Connector, MCP Service
- Decision Table, When Rule, Validate, Edit Validate
- Job Scheduler, Queue Processor, SLA, Notification, Correspondence
- Report Definition, Application Setting, Ruleset/Version
- PegaUnit and Application Test Cases

### Step 3: Fill in the form

Each rule type has its own set of fields. For a **REST Connector** the form asks for:

- Connector name and description
- HTTP method and endpoint URL, and where the URL comes from
- Authentication type and profile
- Request and response JSON samples
- The class the rules apply to
- Request and response Data Transform names
- Data Page name, structure, scope and reload policy
- Timeout, TLS/truststore, pagination and HTTP 4xx/5xx error handling

All of this is captured at once, before any rule is generated.

## Example results

### REST Connector (Moojoo Connect)

From one completed form, Copilot:

- Created and attached a `MoojooRest` branch to LoanPro.
- Generated the Property, the Connect REST rule (with query string and resource path parameters), the JSON response mapping, the response Data Transform and the `D_Moojoo` Data Page.
- Skipped the request Data Transform, because a GET request has no body. This followed the user's choice in the form.

### Case Type (Housing Loan)

From the case type form, Copilot built a runnable case type with four stages: Create, Income Verification, Underwriting and Resolution. The supporting rules were generated in a new branch:

- Flows and Flow Actions
- Views and Properties
- Field Values and When rules
- An SLA, a Notification, Correspondence and an Attachment Category

When it found a design gap, it asked one focused question instead of guessing. In this case, the new Work class would not inherit the existing loan flows, so it asked whether to create the supporting rules.

## Benefits

- **Fewer AI round-trips:** the needed input is collected before generation.
- **Consistent output:** every developer gives the same structured details for a given rule type.
- **Faster onboarding:** you don't need to be good at writing prompts. If you know Pega, you can fill in the form.
- **Safer by design:** the application, access group and branch are confirmed first, and nothing is created until the context is verified.
- **Clear results:** Copilot lists each created rule by its full rule key and timestamp. It also reports any Pega Unit warnings and what was not verified, such as whether the endpoint was actually called.

## What's next

- Fill more fields with sensible defaults to shorten the forms. For example, timeout, pagination and TLS could often stay at their defaults.
- Add more rule types and build scenarios that combine several rule types.
- Package the skills so teams can share them.

## Try it

Get the `wrapskills` folder, connect Copilot CLI to your lab, and run `execute noplop.md` followed by `execute startbuild.md`. Feedback and ideas for new rule types are welcome.
