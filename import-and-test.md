# Import and test checklist

## Before import

- [ ] Use the sanitised workflow JSON in this repository.
- [ ] Have an n8n workspace and test Google Sheets/Gmail accounts available.
- [ ] Prepare a test spreadsheet with tabs and columns that match the workflow's node mappings.
- [ ] Use fictional candidate and requisition data only.

## Import

1. In n8n, open **Workflows** and choose **Import from File**.
2. Select `workflow/recruitment-workflow-sanitized.json`.
3. Open each Google Sheets node and reselect the spreadsheet and worksheet. All resource references in the public export are placeholders.
4. Reconnect the Google Sheets and Gmail credentials.
5. Replace `approver@example.com` and `onboarding@example.com` with controlled test inboxes.
6. Confirm the form has the three stage choices: `Hiring Request`, `Add Candidate`, and `Interview Result`.

## Suggested test cases

### Hiring Request

- Submit a complete request with a job title, positive headcount and positive budget.
- Verify that a requisition row is created with a generated requisition ID and `Pending` status.
- Approve it through the Gmail approval step and verify that the status becomes `Approved`.
- Repeat with a rejected approval and verify `Rejected`.
- Submit incomplete information and verify `Returned for Completion`.

### Add Candidate

- Use an approved requisition ID and fictional candidate details.
- Verify that a candidate row is created with a generated recruitment ID, `Applied` status and the initial next action.
- Try an unapproved or unknown requisition ID and verify that a candidate is not added.

### Interview Result and Onboarding

- Submit a Round 1 pass and verify the next action becomes `Schedule Round 2 (HR)`.
- Submit a Round 2 - HR pass and verify the workflow proceeds to selection and onboarding.
- Submit a fail result and verify the candidate is marked failed/rejected.
- Verify the onboarding record and notification email using dummy candidate data.

## Important configuration notes

- The sanitised JSON intentionally removes environment-specific credential references and webhook IDs.
- Google spreadsheet IDs and worksheet IDs are placeholders. Re-select actual resources in every Google Sheets node after import.
- The workflow's emails are placeholders; replace them before sending any email.
- Run all tests in a non-production workspace first. Do not use real candidate personal data for public demos.
