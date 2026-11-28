# Smart Lead Capture & Qualification

An AI-assisted lead management workflow built with **n8n, Google Forms, Google Sheets, Google Gemini and Gmail**. The system captures property enquiries, standardises lead data, checks for duplicates, scores each new lead, stores the assessment and sends email notifications for HOT and WARM leads.

> **Project status:** Version 1.0 — core workflow built, published and tested with mock submissions. The scoring rubric has been refined; further validation with real-world enquiries is planned.

## What it does

1. Captures property enquiries through a Google Form.
2. Receives new response rows through an n8n Google Sheets Trigger.
3. Standardises form fields into a consistent lead data structure.
4. Checks the Qualified Leads sheet for an existing Lead ID to prevent repeat processing.
5. Sends new leads to Google Gemini for structured qualification.
6. Combines the original lead details with the AI assessment.
7. Appends the result and follow-up tracking fields to Google Sheets.
8. Routes leads by classification:
   - **HOT:** sends an email notification.
   - **WARM:** sends an email notification.
   - **COLD:** stores the lead without sending an email.
9. Uses a separate n8n error workflow to send an email when the main workflow encounters an execution error.

## Architecture

```mermaid
flowchart TD
    A[Google Form] --> B[Google Sheets: Raw Responses]
    B --> C[Google Sheets Trigger]
    C --> D[Standardise Lead Data]
    D --> E[Look up Lead ID in Qualified Leads]
    E --> F{Already exists?}
    F -- Yes --> G[Stop: duplicate]
    F -- No --> H[Basic LLM Chain]
    I[Gemini Chat Model] -. model sub-node .-> H
    J[Structured Output Parser] -. output parser sub-node .-> H
    H --> K[Combine lead data + AI assessment]
    K --> L[Append to Qualified Leads]
    K --> M{Classification}
    M -- HOT --> N[HOT email]
    M -- WARM --> O[WARM email]
    M -- COLD --> P[No email action]
```

### Error handling

```mermaid
flowchart TD
    A[Main workflow execution error] --> B[Error Trigger workflow]
    B --> C[Email error notification]
```

The error handler is a separate workflow configured in the main workflow's **Error Workflow** setting.

## Technology stack

| Component | Purpose |
|---|---|
| n8n (self-hosted) | Workflow orchestration |
| Google Forms | Lead intake form |
| Google Sheets | Raw responses and qualified-lead register |
| Google Gemini | AI-assisted lead assessment |
| Structured Output Parser | Enforces the expected JSON output structure |
| Gmail | HOT/WARM notifications and error alerts |

## Lead qualification

The AI returns a score from 0–100, a classification, urgency, a score breakdown, reasoning, a recommended action and missing information.

The scoring rubric allocates points across:

| Factor | Maximum |
|---|---:|
| Moving urgency | 30 |
| Budget clarity | 25 |
| Location clarity | 20 |
| Property requirements | 15 |
| Additional requirements | 10 |
| **Total** | **100** |

Classification thresholds:

- **HOT:** 75–100
- **WARM:** 45–74
- **COLD:** 0–44

Urgency is assessed separately from the total score. The rubric includes guidance for incomplete or vague responses so that generic entries do not receive the same credit as actionable requirements.

## Repository layout

```text
smart-lead-capture-qualification/
├── README.md
├── docs/
│   ├── system-architecture.md
│   ├── workflow-documentation.md
│   └── testing-and-validation.md
├── workflows/
│   └── (sanitised n8n workflow exports to be added)
├── screenshots/
│   └── (sanitised screenshots to be added)
└── .gitignore
```

## Running the project

This project was developed and tested using a local, self-hosted n8n instance.

1. Run your n8n instance.
2. Import the sanitised workflow exports from `workflows/` once added.
3. Reconnect your own Google Sheets, Gemini and Gmail credentials in n8n.
4. Update spreadsheet and form references to your own resources.
5. Confirm the Error Workflow setting points to your imported error-handler workflow.
6. Test with mock leads before enabling the workflow for real enquiries.

The workflow exports are intentionally not included until they have been reviewed and stripped of credential references, personal data and environment-specific identifiers.

## Testing status

The builder reported that the final mock-lead verification checklist was completed successfully. The checks covered new-lead processing, duplicate prevention, AI output, saving results, HOT/WARM email routing, and the no-email COLD path.

The revised scoring rubric has not yet been fully validated against a representative set of real enquiries. See [Testing and validation](docs/testing-and-validation.md).

## Security and privacy

- Never commit API keys, OAuth tokens, passwords, credential exports or private webhook URLs.
- Use placeholder or synthetic lead data in screenshots and examples.
- Review exported n8n JSON before committing it; remove credential data and sensitive identifiers.
- Restrict access to the Google Form and Sheets according to the intended business process.
- Obtain appropriate permission before processing real customer contact details.
- This repository documents a prototype workflow; operational use requires appropriate access controls, backups and privacy practices.

## Current limitations and next improvements

- The workflow currently runs on a local n8n environment; it depends on that environment being available for executions.
- The AI assessment is decision support, not a substitute for an agent reviewing a lead.
- The scoring rubric needs broader validation and tuning using representative enquiries.
- Automated follow-up reminders are intentionally deferred until there is a real agent/client process to support.

Possible future improvements include follow-up reminders, configurable scoring thresholds, richer reporting and deployment to a reliable hosted n8n environment.

## Author

**Isaac Mwangi**  
GitHub: [@ismwangi](https://github.com/ismwangi)

## License

No license has been added yet. Unless a license is added, standard copyright applies and reuse is not automatically permitted.
