
# Pega Data Model Build Prompt

## Mandatory fresh branch setup

- When Branching: auto-derived - The actual branch name will be derived automatically during execution, based on the rule type, user-provided values, and relevant build context. and set the branch name to NEW_BRANCH_ID, and do not ask for NEW_BRANCH_ID.
- When is NOT Branching: auto-derived use the NEW_BRANCH_NAME for NEW_BRANCH_ID.
- Follow `methodology-rule-authoring` and the platform's branch-management workflow (including `D_pxCreateBranchAndAddToTopApplication` where available). Validate the ID and confirm the new branch is attached to the target application before authoring.
- Use the returned `branchID` for every rule creation, update, copy, and dependency write in this build. Never write to a base ruleset or fall back to an existing branch if branch creation fails.
- If branch creation cannot be completed, stop and report the blocker before making any rule changes.
Use [`AppContext.md`](AppContext.md) as the source of truth for the target application, data class, case classes, and authoring context. Confirm the active Pega application and intended branch through Pega before authoring. Do not assume the application currently selected in Pega is the one in `AppContext.md`.

## Goal

Design and implement the requested data model changes in the selected application: properties, embedded page/page-list structures, and any explicitly requested relationships. This prompt is for shaping fields on an existing class; creating a new reusable Data Object is routed to `data_object_prompt.md`.

## Gather requirements

Ask the user to describe the data structure or business need, then collect any missing information needed to author safely:

- Target class or case type and where the data belongs.
- Each field's business meaning, desired label, type, and whether it is required.
- Whether each field is scalar, a single embedded page, a page list, or a reference to a reusable Data Object or system of record.
- For each relationship, whether the data should be embedded as a snapshot or referenced so it remains current.
- Any identifier/business key, uniqueness rules, choices, validation, calculated-field logic, or reporting/search requirements.
- Whether the change is for an existing class or a new class.

Do not invent business fields or field semantics. If a choice changes storage, identity, or runtime behavior (for example key parts, embedded versus referenced data, or paragraph rendering), ask before authoring.

## Required workflow

1. **Load Pega skills first.** Call `list-skills`, then load `methodology-rule-authoring`, `methodology-case-data-modeling`, and the relevant rule skills, at minimum `rules-rule-obj-property`. Load `rules-rule-obj-class` for new classes, `rules-rule-classmetadata` for Data Designer metadata/primary fields, and `rules-rule-declare-pages` for data-page bindings.
2. **Confirm application and branch.** Read `AppContext.md`, call `get-application`/`list-available-applications`, confirm the target application and intended existing branch, and follow the branch workflow in `methodology-rule-authoring`. Never write to a base ruleset. Do not create a branch or add a branch without the user's required confirmation.
3. **Inspect before changing.** Search the target class for each property and class rule. Read existing rules before updating them. Reuse existing properties when their names and types are correct; do not create duplicates or change an existing property's immutable type.
4. **Agree on a field inventory.** Present or internally establish a clear inventory before writing: JSON/business field, Pega property name, class, property mode/type, label, required/optional, and relationship/storage choice. Derive names consistently from the user's terms, and check for reserved/inherited-name collisions. Ask about unresolved design decisions.
5. **Create dependencies first.** If the agreed model needs a new embedded class, create the class before its properties. For a new reusable Data Object, stop this flow and use `data_object_prompt.md`. Create all needed properties before Data Transforms, views, or data pages that reference them.
6. **Create or update rules.** Use the matching rule-type skill and a top-level example as a template for every rule type. For properties, use `Rule-Obj-Property` and the correct `pyPropertyMode` API values (`String`, `Page`, `PageList`, `StringList`, etc.). Use the corresponding scalar type configuration from the examples; do not treat a display label such as “Text” as the `pyPropertyMode`. Pass the selected branch to every write.
7. **Handle primary fields and bindings only when requested.** If changing Data Designer primary/highlighted fields or data-page bindings, follow `rules-rule-classmetadata`; inspect existing Class Metadata and matching views, preserve existing fields, and update the required paired surfaces. Ensure referenced data pages exist before binding them.
8. **Verify every write.** Read back each created/updated rule with `get-rule(detail="full")`. Confirm class, branch/ruleset, property name, mode/type, page class, and key/metadata references. Run applicable tests only if they do not trigger external side effects; never call external endpoints unless the user explicitly asks for a test.
9. **Report.** Summarize the implemented model, list the rule keys, report warnings/validation messages, and clearly note anything deferred.

## Modeling safeguards

- Keep procedural lifecycles in Work/Case classes and reusable non-process entities in Data classes.
- Choose **embedded Page/PageList** for case-specific snapshots and **referenced Page/PageList** for shared or system-of-record data, after confirming the intended freshness behavior.
- Choose Data Object key parts before any data page or data-table operation can provision a physical table. Ask the user to confirm business keys; changing keys later can be blocked and affect stored records.
- Use `pyPropertyName` as the property identity field. Do not try to change `pyPropertyMode` or `pyStringType` on an existing property.
- Avoid case-insensitive collisions with inherited properties and common reserved names such as `Message`, `Name`, `Status`, `Type`, `Label`, `Description`, `Key`, `Value`, and `ID`; use a domain-specific alternative when needed.
- For long-form paragraph fields, ask whether content is plain text or rich text before creating the property.
- For fixed dropdown values, use the complete prompt-list pattern from the property skill; do not create a dropdown with only some of its required fields.
- If the user asks to expose fields for searching/reporting, clarify that properties may need database-column exposure and handle that only with explicit, platform-supported guidance.
- Do not create case or Data Object classes as a workaround for an unsupported authoring operation.

## User Input
### Required inputs
- Requested data model specification: [DATA_MODEL_SPECIFICATION]
### Optional or conditional inputs
- None specified.
