---
name: audit-readiness
description: Prepare a company for an audit - financial audit, tax inspection, SOC 2 / ISO 27001 assessment, or investor due diligence. Builds a gap assessment, evidence request list (PBC), remediation plan, and audit-week logistics pack. Triggers on "audit prep", "we have an audit", "SOC 2", "ISO 27001", "tax inspection", "audit readiness", or "PBC list".
---

# Audit Readiness

## Workflow

### Step 1: Identify the Audit Type

| Type | Auditor focus | Primary evidence |
|---|---|---|
| Financial statement audit | balances, cut-off, going concern | GL, bank statements, contracts, invoices |
| Tax inspection | filings vs. books, deductibility, transfer pricing | returns, ledgers, intercompany agreements |
| SOC 2 / ISO 27001 | control design + operating effectiveness | policies, access reviews, tickets, logs |
| Investor / acquirer DD | everything above plus legal and commercial | full data room (see `data-room` skill) |

Confirm: audit type, period under audit, deadline, who the auditor is, and whether this is first-year (expect design focus) or recurring (expect samples).

### Step 2: Gap Assessment

For each area in scope, build a three-column assessment:

| Requirement | Current state | Gap / risk |
|---|---|---|

Rate each gap **High / Medium / Low** by likelihood of a finding. Sources for "current state": existing SOPs (see `sop-builder`), corporate records (see `corporate-records`), and what the team describes. Mark anything asserted but undocumented as `[UNVERIFIED]` - auditors will not accept it either.

### Step 3: Evidence Request List (PBC)

Produce a prepared-by-client list the team can execute:

| # | Item | Period | Owner | Source system | Status |
|---|---|---|---|---|---|

Rules:
- One artifact per row; "all contracts" is not an item, "customer contracts > $50k signed in FY25" is.
- Owner is a person/role, not a team.
- Evidence must be **point-in-time correct**: a policy approved after period-end does not cover the period.

### Step 4: Remediation Plan

For each High/Medium gap: action, owner, due date, and what evidence will exist afterwards. Sequence so that anything needing time-in-operation (e.g. 3 months of access reviews for SOC 2 Type II) starts first. Be explicit about what **cannot** be fixed before the audit - prepare a disclosure narrative instead of hiding it.

### Step 5: Audit-Week Pack

- Single point of contact and request-tracking log
- Folder structure mirroring the PBC list
- Briefing note for interviewees: answer what is asked, say "I'll follow up" rather than guessing, never speculate about other departments

### Output

Deliver: gap assessment, PBC list, remediation plan (each as its own document), and a one-page readiness summary with a Red/Amber/Green verdict per area.
