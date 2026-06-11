---
name: sop-builder
description: Draft and maintain standard operating procedures (SOPs) and internal policies for a startup or growing company - finance, HR, security, vendor management, and more. Produces audit-friendly procedure documents with owners, review cycles, and version history. Triggers on "write a procedure", "SOP", "internal policy", "document our process", or "procedure for [area]".
---

# SOP Builder

## Workflow

### Step 1: Scope the Procedure

Gather or ask for:
- **Process area**: e.g. expense approval, hiring, access management, incident response, vendor onboarding, month-end close
- **Company context**: headcount, legal form, jurisdiction, regulated or not
- **Existing material**: any current draft, wiki page, or tribal-knowledge description to formalize
- **Driver**: internal hygiene, investor/customer requirement, certification (e.g. SOC 2, ISO 27001), or upcoming audit

### Step 2: Standard SOP Structure

Every procedure document uses this skeleton:

```
1. Purpose            - why this procedure exists, what risk it controls
2. Scope              - who and what it applies to (teams, systems, thresholds)
3. Roles              - owner, approver, performers (use role titles, not names)
4. Procedure          - numbered steps, decision points, escalation paths
5. Controls           - approvals, segregation of duties, logs/evidence produced
6. Exceptions         - how deviations are requested, approved, and recorded
7. References         - related policies, systems, regulations
8. Revision history   - version, date, author, summary of change
```

### Step 3: Draft Rules

- Write steps as imperative actions a new hire could follow without context.
- Every approval step names the approving **role** and the threshold that triggers it (e.g. "expenses > $1,000: CFO approval").
- Every control step states what **evidence** it leaves behind (ticket, signed form, log entry) - this is what auditors sample.
- Flag any step that currently has no system of record with `[NO EVIDENCE TRAIL]` so the gap is visible.
- Keep one procedure per document; cross-reference instead of nesting.

### Step 4: Metadata Block

Top of every SOP:

| Field | Value |
|---|---|
| Document ID | SOP-<area>-<nn> |
| Owner | role |
| Approved by | role, date |
| Effective date | |
| Review cycle | annual unless regulation requires shorter |
| Version | semantic, e.g. 1.2 |

### Step 5: Output

Deliver the SOP as a standalone markdown document, plus a one-line entry for the company's procedure register (ID, title, owner, last review, next review).
