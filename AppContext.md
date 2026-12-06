# LoanPro Application Context

Verified through the Pega Infinity Authoring tools for the selected application and access group.

## Application

- **Name:** LoanPro
- **Version:** `01.01.01`
- **Application key:** `RULE-APPLICATION LOANPRO 01.01.01`
- **Label:** Loan Processing Application
- **Organization:** `LBNK`
- **Access group:** `LoanPro:Authors`
- **Application alias:** `loan-processing-application`
- **Availability:** Yes
- **Layer classification:** Standard
- **Constellation application:** Yes

## Application classes

- **Data class:** `LBNK-LoanPro-Data`
- **Link class:** `LBNK-LoanPro-Link`
- **UI pages class:** `LBNK-LoanPro-UIPages`
- **Ruleset:** `LoanPro`

## Case types

| Case type | Implementation class | Prefix | Work pool |
|---|---|---|---|
| LoanApplication | `LBNK-LoanPro-Work-LoanApplication` | `L-` | `LBNK-LoanPro-Work` |
| HousingLoan | `LBNK-LoanPro-Work-HousingLoan` | Not confirmed | `LBNK-LoanPro-Work` |

Pega lists **Loan Application** (`LBNK-LoanPro-Work-LoanApplication`) as creatable. HousingLoan was authored in the `HousingLoan` branch; the default case-type listing still shows only the base Loan Application rule.

## Data objects

| Name | Class |
|---|---|
| Applicant | `LBNK-LoanPro-Data-Applicant` |
| Applicant Incomes | `LBNK-LoanPro-Data-ApplicantIncomes` |

## Built-on application stack

| Application | Version |
|---|---|
| Constellation | `01.01` |

## Available branches

- `HousingLoan`
- `TestConnect`
- `test_xzy_loan`

## Branch Context

- **Active branch:** `HousingLoan`
- **Branch ruleset:** `LoanPro_Branch_HousingLoan`, version `01-01-01`
- **Work:** Independent HousingLoan Work class, supporting views and flow actions, conditional rules, SLA, applicant email notification, start/create/income-verification/underwriting flows, and a four-stage case type with Approved/Declined/Withdrawn alternate outcomes.
- **Merge state:** Branch-authored rules remain unmerged.
