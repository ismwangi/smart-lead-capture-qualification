# System Architecture

## 1. Purpose

The system automates the initial handling of property enquiries. It captures lead details, prevents a previously processed lead from being qualified again, uses an LLM to assess the enquiry, stores the result and notifies the team about higher-priority leads.

## 2. High-level components

| Component | Responsibility |
|---|---|
| Google Form | Collects enquiry details |
| Raw Responses spreadsheet | Stores form submissions |
| Google Sheets Trigger | Starts the workflow when a new response row is detected |
| Edit Fields / standardisation node | Maps form headers to stable internal field names |
| Google Sheets lookup | Searches the qualified-leads register for the Lead ID |
| Merge + IF | Combines lookup data with the incoming lead and determines whether it is a duplicate |
| Basic LLM Chain | Sends the lead to the qualification prompt |
| Gemini Chat Model | Provides the language model |
| Structured Output Parser | Constrains the model response to the expected JSON schema |
| Merge | Rejoins the original lead fields and AI assessment |
| Google Sheets append | Saves the qualified lead and tracking fields |
| Switch | Routes by HOT, WARM or COLD classification |
| Gmail | Sends HOT/WARM alerts |
| Error Trigger workflow | Sends an alert when the main workflow fails |

## 3. Main data flow

```mermaid
flowchart TD
    A[Form submission] --> B[Raw response row]
    B --> C[Trigger]
    C --> D[Standardise fields and create Lead ID]
    D --> E[Search Qualified Leads by Lead ID]
    E --> F[Merge lookup result with incoming lead]
    F --> G{Duplicate?}
    G -- Yes --> H[End without reprocessing]
    G -- No --> I[AI qualification]
    I --> J[Combine original lead + assessment]
    J --> K[Append qualified lead]
    J --> L[Switch by classification]
    L -->|HOT| M[HOT notification]
    L -->|WARM| N[WARM notification]
    L -->|COLD| O[No notification]
```

## 4. Duplicate prevention

A Lead ID is generated from the form submission timestamp. The workflow searches the Qualified Leads sheet for that ID.

The lookup node is configured to always output data so that the workflow can continue when no match is found. The lookup result is combined with the incoming lead. An IF node checks whether the lookup returned a row number:

- A matching row indicates that the lead has already been processed; the duplicate route stops.
- No matching row indicates a new lead; it continues to AI qualification.

This prevents the same identified submission from being appended and notified repeatedly. It does not establish that two different submissions from the same person are duplicates; that would require a separate business rule, such as matching email/phone plus an appropriate time window.

## 5. AI qualification

The Basic LLM Chain uses a Google Gemini Chat Model and a Structured Output Parser. The parser enforces the response shape expected by downstream nodes.

The assessment includes:
- Qualification score (0–100)
- HOT/WARM/COLD classification
- Urgency (HIGH/MEDIUM/LOW)
- Breakdown across five scoring factors
- Short reasoning
- Recommended action
- Missing information

See [Workflow documentation](workflow-documentation.md) for the scoring factors and field mappings.

## 6. Storage and notifications

The merged lead and AI result are appended to the Qualified Leads spreadsheet. Follow-up tracking columns include status, date and agent notes. New records start with a Follow-up Status of `New`.

The classification switch routes HOT and WARM leads to separate Gmail notifications. COLD leads remain stored in the sheet without a notification.

## 7. Error handling

A separate workflow starts with an Error Trigger and sends an email containing available execution details, such as workflow name, execution ID, last node executed, error message and execution URL.

## 8. Runtime boundary

The project was built in a local self-hosted n8n environment. Publishing/activating a workflow in that instance does not make it a public cloud service. The host machine, Docker environment, network and connected services must be available for scheduled or event-driven executions.
