# Pega Data Object Design Handoff — Manual Data Designer Required

## Mandatory fresh branch setup

- When Branching: auto-derived - The actual branch name will be derived automatically during execution, based on the rule type, user-provided values, and relevant build context. and set the branch name to NEW_BRANCH_ID, and do not ask for NEW_BRANCH_ID.
- When is NOT Branching: auto-derived use the NEW_BRANCH_NAME for NEW_BRANCH_ID.
- Follow `methodology-rule-authoring` and the platform's branch-management workflow (including `D_pxCreateBranchAndAddToTopApplication` where available). Validate the ID and confirm the new branch is attached to the target application before authoring.
- Use the returned `branchID` for every rule creation, update, copy, and dependency write in this build. Never write to a base ruleset or fall back to an existing branch if branch creation fails.
- If branch creation cannot be completed, stop and report the blocker before making any rule changes.
Creating a Data Object is not supported through the authoring agent. Use this prompt to gather and organize the design requirements only, then create the object directly in Data Designer in Infinity Studio. Do not call rule-authoring tools to create a Data Object or use a class rule as a workaround.

Use [`AppContext.md`](AppContext.md) as the source of truth for the target application.

## User Input
### Required inputs
- Data Object name: [DataObjectName]
- Data Object label: [Human-readable label, e.g. "Flight Segment"]
- Data Object description: [Brief description of what this data object represents]
- Apply-to class: [Apply-to class]
- Property name: [PropertyName]
- Property type: [Text | Integer | Decimal | Date | DateTime | TrueFalse | Page | Page List]
- Property label: [Display label]
- Property required status: [Yes | No]
- Data source type: [Report Definition | Activity | REST Connector | Data Transform]
### Optional or conditional inputs
- None specified.

## Data Object specification

Data Object Identity
Name: [DataObjectName] (PascalCase, e.g. FlightSegment)
Label: [Human-readable label, e.g. "Flight Segment"]
Description: [Brief description of what this data object represents]

Class
Apply-to class: [Apply-to class]-[DataObjectName]
Do not map this class to pr_other. Use a dedicated database table.

Properties
Define each property with the following details (repeat for each field):
Property name: [PropertyName]
Type: [Text | Integer | Decimal | Date | DateTime | TrueFalse | Page | Page List]
Label: [Display label]
Required: [Yes | No]

Data Pages
List data page name: D_[DataObjectName]List
Single-record data page name: D_[DataObjectName]
Data source type: [Report Definition | Activity | REST Connector | Data Transform]

## Agent instructions

Confirm the data object design and explain that creation must be completed by the user in Data Designer. Do not invoke `create-rule` or represent the object as created. Provide the completed specification, including class, identifier/key decision, properties, and data-page plan, for manual implementation.
