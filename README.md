# Recruitment Workflow Automation

An **n8n-based recruitment operations workflow** that brings hiring-request approval, candidate intake, interview outcome tracking and onboarding handoff into one staged process.

> **Portfolio note:** This repository contains a sanitised n8n workflow export. It is a workflow-automation project, not an AI candidate-screening model. The exported workflow uses form inputs, conditional rules, Google Sheets and Gmail; it does not contain an LLM/GenAI node or automated candidate-scoring logic.

## At a glance

- **Platform:** n8n
- **Trigger:** n8n Form Trigger
- **Routing:** Switch by recruitment stage, followed by conditional checks
- **Data store:** Google Sheets
- **Notifications and approval:** Gmail
- **Workflow stages:** Hiring Request → Add Candidate → Interview Result → Selection and Onboarding handoff

## Business problem

Recruitment activity is often spread across separate forms, spreadsheets and email conversations. This can make it harder to maintain a clear requisition status, confirm approval before candidate processing, track interview outcomes and hand selected candidates to onboarding.

This workflow demonstrates a structured, stage-based approach to managing those operational handoffs.

## Workflow overview

A single form captures the stage and the fields relevant to that stage. The `Route by Stage` node directs the submission to one of three paths.

```mermaid
flowchart TD
    A[Recruitment Start Form] --> B{Route by Stage}

    B -->|Hiring Request| C[Prepare Requisition]
    C --> D[Save Requisition to Google Sheets]
    D --> E{Required details complete?}
    E -->|Yes| F[Request HR Approval by Gmail]
    E -->|No| G[Mark Returned for Completion]
    F --> H{Approved?}
    H -->|Yes| I[Mark Approved]
    H -->|No| J[Mark Rejected]

    B -->|Add Candidate| K[Find Requisition]
    K --> L{Requisition approved?}
    L -->|Yes| M[Add Candidate to Recruitment Sheet]
    L -->|No| Z[Recruitment Output]

    B -->|Interview Result| O{Interview result = Pass?}
    O -->|No| P[Mark Interview Failed]
    O -->|Yes| Q[Mark Interview Passed]
    Q --> R{Round 2 - HR?}
    R -->|No| Z
    R -->|Yes| T[Find Candidate]
    T --> U{Ready for Selection?}
    U -->|Yes| V[Mark Selected]
    V --> W[Add Candidate to Onboarding Sheet]
    W --> X[Find Position Details]
    X --> X2[Find Grade / Band]
    X2 --> Y[Email Onboarding Team]

    I --> Z
    J --> Z
    G --> Z
    M --> Z
    P --> Z
    U -->|No| Z
    Y --> Z
```

## What the workflow does

### 1. Hiring Request

- Captures job title, department, location, headcount, budget and hiring manager.
- Generates a requisition ID and request date, and initially marks the request as `Pending`.
- Writes the request to Google Sheets.
- Checks that the job title is present and headcount and budget are greater than zero.
- Sends an approval request through Gmail and waits for an approval response.
- Updates the requisition status to `Approved`, `Rejected` or `Returned for Completion`.

### 2. Add Candidate

- Captures the requisition ID, candidate name, recruitment source and recruiter.
- Looks up the requisition and checks that its approval status is `Approved`.
- Creates a recruitment ID and application date, then adds the candidate to the recruitment sheet.
- Sets the initial stage status to `Applied` and the next action to `Schedule Round 1 (Hiring Manager)`.

### 3. Interview Result, Selection and Onboarding

- Captures the recruitment ID, interview round, result and feedback.
- Records pass/fail outcomes and updates the candidate's stage status and next action.
- A Round 1 pass sets the next action to schedule the HR round; a Round 2 - HR pass proceeds to the selection check.
- When the candidate is ready for selection, the workflow marks the candidate as selected, adds an onboarding record, looks up position and grade/band details, and emails the onboarding team.

## Main components

| Component | Purpose |
|---|---|
| n8n Form Trigger | Captures the recruitment stage and stage-specific fields |
| Switch / If nodes | Routes work by stage and validates approval/interview conditions |
| Set nodes | Prepares requisition identifiers, dates and workflow status fields |
| Google Sheets | Stores and updates requisitions, candidate records and onboarding records; also looks up position and band details |
| Gmail | Sends requisition approval requests and onboarding handoff notifications |

## Repository contents

```text
recruitment-workflow-automation/
├── README.md
├── workflow/
│   └── recruitment-workflow-sanitized.json
└── docs/
    ├── architecture.mmd
    └── import-and-test.md
```

## Import and configure in n8n

1. In n8n, use **Import from File** and select `workflow/recruitment-workflow-sanitized.json`.
2. Reconnect Google Sheets and Gmail credentials in the imported nodes.
3. Re-select the correct Google spreadsheet and worksheet for every Google Sheets node. The original spreadsheet and worksheet references have intentionally been replaced with placeholders in this public copy.
4. Replace `approver@example.com` and `onboarding@example.com` with your own test recipients.
5. Review the form fields, sheet column names, approval destination and email templates.
6. Test each stage using fictional data before activating the workflow.

See [docs/import-and-test.md](docs/import-and-test.md) for a practical checklist.

## Responsible-use boundaries

- The workflow records and routes information supplied by the form; it does not autonomously assess candidate suitability.
- Requisition approval is handled through a human approval step.
- Interview outcomes are provided through the form and processed using explicit pass/fail rules.
- Use fictional candidate information in demos and public screenshots. Do not commit real CVs, candidate contact details, employee data, credentials, webhook URLs or private spreadsheet links.
- This export has not been independently executed in your n8n environment. Reconnect services and validate all branches before operational use.

## Possible next improvements

- Add duplicate checks for requisition and candidate submissions.
- Add explicit error handling and an exception log for Google Sheets and Gmail failures.
- Add stronger validation for required form fields and valid requisition/candidate IDs.
- Add a timestamped audit trail for approval and interview updates.
- Add role-based access and retention controls before using real candidate data.

## Project status

Portfolio / learning project. The workflow export is provided for review and demonstration; live credentials and connected Google Sheets are not included.
