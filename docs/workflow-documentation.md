# Workflow Documentation

## 1. Intake and standardisation

A Google Sheets Trigger watches the raw form-response spreadsheet for new rows.

The standardisation step maps form column names to consistent internal keys:

| Internal field | Form response field |
|---|---|
| `full_name` | Full Name |
| `email` | EmailAddress |
| `phone` | Phone Number |
| `location` | Preferred Location |
| `property_type` | Property Type |
| `budget` | Budget (KES) |
| `moving_timeline` | Moving Timelines |
| `additional_requirements` | Additional Requirements |
| `submission_timestamp` | Timestamp |
| `lead_id` | Generated from Timestamp |

The standardised structure makes downstream expressions independent of the original form's display labels.

## 2. Duplicate check

The workflow looks up the generated Lead ID in the Qualified Leads sheet. The lookup is configured to always output data, including when no match is found. A merge step combines the lookup result with the incoming lead. An IF condition checks for a returned row number.

A duplicate stops at this point. A new lead proceeds to AI qualification.

## 3. AI assessment

The Basic LLM Chain receives the standardised lead details. It uses Gemini as its chat model and a Structured Output Parser to enforce the expected output format.

### Scoring factors

| Factor | Maximum | What is assessed |
|---|---:|---|
| Moving urgency | 30 | How soon the person intends to move |
| Budget clarity | 25 | Whether a usable numeric budget or range is supplied |
| Location clarity | 20 | How specifically the preferred location is identified |
| Property requirements | 15 | Whether the property type and useful configuration details are stated |
| Additional requirements | 10 | Whether extra preferences are specific and actionable |

The prompt instructs the model not to award high marks for generic entries, not to double-count information and to distinguish completeness of information from affordability or readiness.

### Classification thresholds

| Score | Classification |
|---:|---|
| 75–100 | HOT |
| 45–74 | WARM |
| 0–44 | COLD |

Urgency is a separate assessment:
- HIGH: intended move within approximately two weeks.
- MEDIUM: intended move within approximately one month.
- LOW: later than one month, or unclear.

The exact prompt should be reviewed in the exported workflow before making changes to the rubric.

## 4. Expected structured output

The parser expects an object containing:

- `qualification_score`: integer from 0 to 100
- `classification`: HOT, WARM or COLD
- `urgency`: HIGH, MEDIUM or LOW
- `score_breakdown`: numeric values for moving urgency, budget clarity, location clarity, property requirements and additional requirements
- `reasoning`: concise explanation
- `recommended_action`: next action for the agent
- `missing_information`: array of missing or unclear details

The parser schema in n8n is the authoritative definition of the exact JSON structure.

## 5. Rejoining data and saving

The original lead data is combined with the LLM result by position. The AI assessment is stored under an `output` object in the merged item.

The Google Sheets append step maps:
- Lead ID and original contact/property fields from the standardised lead.
- Score, classification, urgency, score breakdown, reasoning, recommended action and missing information from the AI output.
- Follow-up Status as `New`.
- Follow-up Date and Agent Notes as blank initial values.

The score breakdown is serialised as JSON text for storage in a spreadsheet cell. Missing-information entries are joined into a readable comma-separated value.

## 6. Classification routing

A Switch node checks the AI classification:
- HOT → HOT notification email.
- WARM → WARM notification email.
- COLD → no email action.

The spreadsheet append and classification routing are parallel branches from the merged data. The record is therefore stored independently of whether an email notification is sent.

## 7. Error workflow

The separate Error Trigger workflow sends an error email. Useful execution fields include:

- `$json.workflow.name`
- `$json.workflow.id`
- `$json.execution.id`
- `$json.execution.mode`
- `$json.execution.lastNodeExecuted`
- `$json.execution.error.message`
- `$json.execution.url`
- `$json.execution.retryOf`
- `$json.execution.error.stack`

Some fields may be absent depending on the execution context. The email template should handle missing values gracefully.

## 8. Follow-up tracking

The Qualified Leads sheet includes:
- Follow-up Status
- Follow-up Date
- Agent Notes

The status dropdown includes New, Contacted, Interested, Viewing Scheduled, Negotiating, Converted and Lost. Automated follow-up reminders are not part of Version 1.0.
