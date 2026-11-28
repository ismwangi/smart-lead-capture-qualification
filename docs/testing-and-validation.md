# Testing and Validation

## 1. Version 1.0 verification

The builder reported completing the final mock-lead verification checklist. The reported checks covered:

- New form submissions trigger the workflow.
- Lead fields are standardised.
- Previously processed Lead IDs are stopped by the duplicate check.
- New leads reach the AI qualification chain.
- Structured output is produced in the expected shape.
- The original lead data and AI assessment are combined.
- Qualified lead records are appended to Google Sheets.
- HOT and WARM classifications trigger their respective emails.
- COLD leads are stored without a notification.
- No unexpected errors or duplicate records were observed during the reported test.

These are builder-reported results, not an independently reproduced test run.

## 2. Scoring rubric validation status

The scoring prompt was refined to better distinguish specific, actionable answers from generic or incomplete answers. In particular, generic additional-requirement entries should receive little or no credit.

The revised rubric has not yet been validated against a representative real-world dataset. Further testing should compare AI scores with assessments made by a human property agent.

## 3. Recommended test cases

| Scenario | Expected behaviour |
|---|---|
| Clear budget, specific location, near-term move | Stronger score; classification depends on total |
| Generic additional requirement such as “Flat” | Low additional-requirements points |
| Missing budget | Zero budget-clarity points and budget listed as missing |
| Vague location such as “Anywhere” | Low location-clarity points |
| Move date more than three months away | Low moving-urgency points and LOW urgency |
| Same Lead ID submitted for processing again | Duplicate route stops before AI |
| HOT classification | HOT email sent and record stored |
| WARM classification | WARM email sent and record stored |
| COLD classification | Record stored; no classification email |
| Gemini/API or downstream node failure | Error workflow sends an alert, where the failure is captured by n8n's error handling |

## 4. Suggested validation method

1. Prepare synthetic test enquiries covering clear, vague, incomplete and contradictory responses.
2. Run each test through the workflow.
3. Record the AI score, classification, urgency and reasoning.
4. Have a human reviewer independently assess the same enquiry.
5. Compare the results and identify systematic over-scoring or under-scoring.
6. Adjust the prompt only when the rubric produces repeatable errors.
7. Re-run the full test set after any prompt or schema change.

Do not use real customer contact details in public test evidence.

## 5. Operational checks before real use

- Confirm Google credentials and spreadsheet permissions.
- Confirm Gemini API access, model availability and usage limits.
- Confirm Gmail sender and recipient settings.
- Confirm both workflows are active/published and the main workflow references the correct error workflow.
- Confirm the n8n host and Docker environment remain available.
- Back up the spreadsheets and workflow exports.
- Review data access, retention and consent requirements.

## 6. Evidence to add to this repository

After sanitising all personal and account information, add screenshots showing:
- Main workflow overview.
- Duplicate-check branch.
- AI qualification and structured output.
- Qualified Leads sheet with synthetic data.
- HOT/WARM notification examples.
- Error notification example.

Export the main and error workflows from n8n only after checking the JSON for credential references, private IDs, webhook URLs and personal data.
