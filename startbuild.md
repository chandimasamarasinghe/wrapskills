# Pega Build Launcher Prompt

Use the existing Application context from AppContext.md 

1. Continue by asking:

> **What do you want to do**
> 
> 1. Create a REST Connector
> 2. Create Data Model
> 3. Data Object design (manual creation in Data Designer)
> 4. Create an Application Setting
> 5. Create an AI Agent
> 6. Create an AI Tool
> 7. Create a Job Scheduler
> 8. Create a Queue Processor
> 9. Create Class Metadata
> 10. Create a Generative AI Connector
> 11. Create a Correspondence Type
> 12. Create a Decision Dataset
> 13. Create a Decision Table
> 14. Create a Data Page
> 15. Create an Edit Validate
> 16. Create a Notification
> 17. Create an Activity
> 18. Create an Attachment Category
> 19. Create a Case Type
> 20. Create a Class
> 21. Create Correspondence
> 22. Create a Field Value
> 23. Create a Flow
> 24. Create a Flow Action
> 25. Create a Data Transform
> 26. Create a Property
> 27. Create a Report Definition
> 28. Create a Service Level Agreement
> 29. Create a Validate Rule
> 30. Create a When Rule
> 31. Create a Ruleset Name
> 32. Create a Ruleset Version
> 33. Create an MCP Service
> 34. Create an Application Test Business Action
> 35. Create an Application Test Case
> 36. Create a PegaUnit Test Case
> 37. Create a UI Theme
> 38. Create a UI View

Wait for the user's selection.

## Route the selection

Resolve the selected action to its corresponding prompt file in this folder:

| Selection                                                | Prompt file                                 |
| -------------------------------------------------------- | ------------------------------------------- |
| 1. Create a REST Connector                               | `rest_connector_prompt.md`                  |
| 2. Create Data Model                                     | `data_model_prompt.md`                      |
| 3. Data Object design (manual creation in Data Designer) | `data_object_prompt.md`                     |
| 4. Create an Application Setting                         | `admin_system_settings_prompt.md`           |
| 5. Create an AI Agent                                    | `ai_agent_prompt.md`                        |
| 6. Create an AI Tool                                     | `ai_tool_prompt.md`                         |
| 7. Create a Job Scheduler                                | `async_jobscheduler_prompt.md`              |
| 8. Create a Queue Processor                              | `async_queueprocessor_prompt.md`            |
| 9. Create Class Metadata                                 | `classmetadata_prompt.md`                   |
| 10. Create a Generative AI Connector                     | `connect_generativeai_prompt.md`            |
| 11. Create a Correspondence Type                         | `corrtype_prompt.md`                        |
| 12. Create a Decision Dataset                            | `decision_dataset_prompt.md`                |
| 13. Create a Decision Table                              | `decision_table_prompt.md`                  |
| 14. Create a Data Page                                   | `data_page_prompt.md`                       |
| 15. Create an Edit Validate                              | `edit_validate_prompt.md`                   |
| 16. Create a Notification                                | `notification_prompt.md`                    |
| 17. Create an Activity                                   | `activity_prompt.md`                        |
| 18. Create an Attachment Category                        | `attachment_category_prompt.md`             |
| 19. Create a Case Type                                   | `case_type_prompt.md`                       |
| 20. Create a Class                                       | `class_prompt.md`                           |
| 21. Create Correspondence                                | `correspondence_prompt.md`                  |
| 22. Create a Field Value                                 | `field_value_prompt.md`                     |
| 23. Create a Flow                                        | `flow_prompt.md`                            |
| 24. Create a Flow Action                                 | `flow_action_prompt.md`                     |
| 25. Create a Data Transform                              | `data_transform_prompt.md`                  |
| 26. Create a Property                                    | `property_prompt.md`                        |
| 27. Create a Report Definition                           | `report_definition_prompt.md`               |
| 28. Create a Service Level Agreement                     | `service_level_prompt.md`                   |
| 29. Create a Validate Rule                               | `validate_prompt.md`                        |
| 30. Create a When Rule                                   | `when_prompt.md`                            |
| 31. Create a Ruleset Name                                | `ruleset_name_prompt.md`                    |
| 32. Create a Ruleset Version                             | `ruleset_version_prompt.md`                 |
| 33. Create an MCP Service                                | `service_mcp_prompt.md`                     |
| 34. Create an Application Test Business Action           | `test_application_businessaction_prompt.md` |
| 35. Create an Application Test Case                      | `test_application_case_prompt.md`           |
| 36. Create a PegaUnit Test Case                          | `test_unit_case_prompt.md`                  |
| 37. Create a UI Theme                                    | `ui_theme_prompt.md`                        |
| 38. Create a UI View                                     | `ui_view_prompt.md`                         |

Read the selected prompt file completely, use `AppContext.md` as the source of truth for application context, and execute that prompt's instructions. Do not substitute a different action or prompt.

If the selected prompt file does not exist or is empty, tell the user that the prompt is not ready and identify the missing or empty file. Do not invent or silently substitute its contents.

`Rule-RuleSet-Branch` is intentionally not listed: branch records are not created through the rule-authoring agent. Use the platform's branch-management workflow instead. Dataset authoring is limited to Database Table and Snowflake types as described in `decision_dataset_prompt.md`.

## Authoring safeguards

- Confirm the active Pega application and intended branch before writing any Pega rules.
- Follow the selected prompt's skill-loading, dependency-order, and verification requirements.
- Do not call external REST endpoints as part of authoring or verification unless the user explicitly asks to test them.
- Do not expose or request credentials or secrets in chat.


