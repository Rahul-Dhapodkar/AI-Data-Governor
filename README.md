# Data Governor: AI-Assisted Data Quality Monitoring & Remediation

An n8n workflow that uses an LLM agent to audit a PostgreSQL database for data-quality issues, asks a human for approval, applies the approved fixes with SQL, and emails a Google Docs report of what happened.

> **Demo project.** Run it only on a test database or a copy of your data, never on production (see [Safety and limitations](#safety-and-limitations)).

## What it does

| Stage | What happens |
|---|---|
| **1. Investigate** | An LLM agent reads the table schema, runs read queries, and audits the database across 10 prompted categories: NULLs, placeholder tokens, inconsistent formats, mixed data types, outliers, duplicates, referential integrity, timestamp anomalies, precision/scale mismatches and schema drift. Each issue is returned as strict JSON and classified as **Fixable with SQL** or **Needs Policy Establishment**. |
| **2. Approve and fix** | Approval gate 1 (email): "start remediation for N fixable issues?" Then the workflow loops over the issues one at a time. Approval gate 2 (email, per issue): Approve / Decline. Only after approval, a second LLM agent writes the fix SQL and runs it through a separate "SQL Query Executor" workflow. |
| **3. Report** | A third LLM agent creates a Google Doc (summary, fixed issues with executed SQL, not-fixed issues, discussion items), shares it, and the workflow emails the link. |

## Flow

```
Manual trigger
  -> [1] Investigator agent -> list of issues (JSON)
  -> Filter: "Fixable with SQL"
  -> Approval gate 1 (Gmail): start remediation?   -- No --> stop
  -> Loop over fixable issues, one at a time
        -> Approval gate 2 (Gmail): approve this issue's fix?
        -> [2] Fixer agent: writes SQL and runs it via SQL Query Executor
        -> Wait 60 s (rate limit)
  -> Merge all issues with their fix results
  -> [3] Reporter agent: Google Doc + share link
  -> Gmail: report link to the approver
```

![Workflow canvas](images/01_workflow_canvas.png)

## Example run

Tested on an AtliQ sales database loaded into PostgreSQL (tables include `dim_customer`, `fact_sales_monthly` and `fact_forecast_monthly`).

> TODO (author): state here whether the data-quality issues were already in the data or were injected by you for testing.

In one run, the investigator found **5 issues**: 4 classified as fixable with SQL and 1 needing a policy decision. After approvals, the report listed:

| Result | Issue |
|---|---|
| Fixed | ISSUE-001: date columns stored as text (changed to `DATE`) |
| Fixed | ISSUE-003: `customer_code` type mismatch across tables |
| Fixed | ISSUE-005: duplicate rows in `fact_sales_monthly` |
| Not fixed | ISSUE-002: `forecast_quantity` stored as text with mixed numeric values |
| Discussion | ISSUE-004: placeholder `UNKNOWN` in the `channel` column (needs a data-entry policy) |

The run took about 5 min 51 s and about 122K tokens in total (includes the 60-second waits between fixes).

### Screenshots

| Execution log | Approval email (ISSUE-001) |
|---|---|
| ![Execution log](images/02_execution_log.png) | ![Approval email 001](images/03_approval_email_issue_001.png) |

| Approval email (ISSUE-003) | Approval email (ISSUE-005) |
|---|---|
| ![Approval email 003](images/04_approval_email_issue_003.png) | ![Approval email 005](images/05_approval_email_issue_005.png) |

| Generated report (top) | Generated report (bottom) |
|---|---|
| ![Report top](images/06_report_top.png) | ![Report bottom](images/07_report_bottom.png) |

## Tech stack

n8n, PostgreSQL, Groq (investigator model: `openai/gpt-oss-20b`), Google Gemini (fixer and reporter), Gmail (approval and report emails), Google Docs and Google Drive (report).

## Setup

1. Install or open n8n.
2. **Import both workflows** from `workflows/`: first `sql_query_executor.json`, then `main_data_governor.json`.
3. Create these credentials in n8n and attach them to the matching nodes (credentials are not included in the export): PostgreSQL, Gmail (OAuth2), Google Docs (OAuth2), Google Drive (OAuth2), Groq API, Google Gemini API.
4. In the main workflow, open the two **Query Tool** nodes (`Query Tool` and `Query Tool1`) and select the **SQL Query Executor** workflow. The workflow ID is blank in the export.
5. In the three Gmail nodes, replace `YOUR_APPROVER_EMAIL` with the approver's address.
6. In the PostgreSQL schema tools, check the schema name (the query uses `public`).
7. In the report agent's Google Docs and Drive tool nodes, choose the folder where the report should be created and shared.
8. Check the chat model nodes. Some node labels say `Gemini-2.5-Flash`; the model actually used is the one selected inside the node.
9. Click **Execute workflow** and respond to the approval emails.

## Safety and limitations

This project is a proof of concept. Please read these before using it.

- **Approvers see the plan, not the final SQL.** The approval email shows the issue ID, description and suggestion. The SQL is written after approval, so the exact statement is not reviewed by a human.
- **No technical safeguards on the executor.** The SQL Query Executor runs any statement it receives with the connected database credential. There is no read-only role, statement allow-list, dry run, transaction with rollback, or audit table. Use a test database.
- **The audit is LLM-driven.** The 10 categories are instructions in a prompt, so results are not deterministic, and detection accuracy has not been measured against a known set of injected issues.
- **Declined fixes.** The `Approved?` node's "false" output is not connected back to the loop, so declining one fix ends that branch without returning to `Loop Over Items`. The remaining issues and the report may not run. Fix: route the declined path back into the loop.
- **Report sharing.** The report agent is prompted to share the Google Doc as "anyone with the link can view". Do not use real or sensitive data with this setting.
- **Rate limits.** A fixed 60-second wait is used between fixes to stay within model rate limits.

## Possible improvements

- Show the generated SQL in the approval email and execute only the approved statement.
- Use a read-only database role for the investigator and a restricted role plus transaction and rollback for fixes.
- Write every executed statement to an audit table.
- Use deterministic SQL checks for the core categories (NULLs, duplicates, orphaned keys) and use the LLM for explanation and fix drafting.
- Build an evaluation set: inject a known number of issues and measure the detection rate and false positives.
- Handle declined approvals, add a schedule trigger, and send notifications to Slack or Teams.

## Author

Rahul Dhapodkar
Email - rahuldhapodkar08@gmail.com
