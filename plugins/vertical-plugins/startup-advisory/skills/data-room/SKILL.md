---
name: data-room
description: Build and maintain a due-diligence data room for fundraising or M&A - index structure, document checklist by category, gap tracking, and Q&A log. Use when preparing for a financing round, sale process, or investor due diligence. Triggers on "data room", "due diligence prep", "DD checklist for our company", "investor docs", or "fundraising documents".
---

# Data Room

## Workflow

### Step 1: Process Context

- **Purpose**: seed/Series A-B financing, debt, M&A sale, or standing "always ready" room
- **Stage of process**: building ahead of outreach vs. responding to a live request list
- **Sensitivity tiers**: what is shared at first look vs. after term sheet (e.g. customer names, code, salaries)

### Step 2: Standard Index

```
01 Corporate          - charter docs, board minutes, cap table, shareholder agreements
02 Financials         - statements, management accounts, budget/model, audit reports
03 Tax                - filings, assessments, open disputes
04 Material contracts - customers, suppliers, partnerships, leases
05 Team               - org chart, key employment agreements, ESOP plan
06 IP & technology    - assignments, registrations, licenses (in/out), open-source use
07 Compliance & legal - licenses/permits, litigation, regulatory correspondence, GDPR
08 Commercial         - pipeline, churn/cohort data, pricing, key metrics definitions
09 Insurance          - policies and claims history
```

Number documents `<folder>.<nn>` so the index, the Q&A log, and the files stay in sync.

### Step 3: Population & Gap Tracking

Track every expected document:

| Ref | Document | Tier | Status (have / drafting / missing / N-A) | Owner | Notes |
|---|---|---|---|---|---|

- Pull corporate documents from the `corporate-records` registers; missing constitutive documents are **High** severity.
- Mark documents that exist but contradict each other (e.g. cap table vs. shareholder agreement) as `[INCONSISTENT]` - these surface in DD as credibility issues, fix before opening the room.
- Redaction pass per tier before anything is shared.

### Step 4: Q&A Log

Once the room is live, maintain one log: question, asker, date, owner, answer, documents added in response. Answers reference document refs, never re-state confidential detail in the log itself.

### Output

Deliver: the index, the gap tracker, and a readiness summary stating what percentage of each folder is populated and the top 5 gaps blocking the process.
