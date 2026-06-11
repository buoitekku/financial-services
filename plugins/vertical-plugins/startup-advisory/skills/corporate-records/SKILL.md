---
name: corporate-records
description: Create and maintain core corporate documentation for a startup - board minutes and resolutions, shareholder registers, cap table hygiene, contracts register, and a corporate records index. Use when formalizing company paperwork or preparing for financing. Triggers on "board minutes", "resolution", "cap table", "corporate documents", "shareholder register", or "contracts register".
---

# Corporate Records

## Workflow

### Step 1: Establish Context

- **Legal form and jurisdiction**: e.g. Delaware C-corp, Polish sp. z o.o., UK Ltd - templates and required registers differ
- **Stage**: pre-incorporation, post-incorporation, post-financing
- **What exists already**: ask for current records before drafting; never overwrite a register you have not seen

> This skill drafts documents for review. Anything constitutive (resolutions, share issuances) must be reviewed by qualified counsel in the company's jurisdiction before signing - state this on every constitutive draft.

### Step 2: Core Record Set

Maintain these registers as living documents:

| Register | Contents |
|---|---|
| Corporate records index | one row per document: ID, type, date, parties, location/link |
| Board register | minutes and resolutions, numbered sequentially per year |
| Shareholder / cap table register | holders, instrument, shares, price, date, vesting |
| Contracts register | counterparty, type, value, start/end, renewal/notice dates, owner |
| Equity grants register | grantee, plan, amount, strike, vesting schedule, board approval ref |

### Step 3: Board Minutes & Resolutions

Standard structure for minutes:

```
- Header: company, meeting date/time/place (or written-consent note), attendees, quorum statement
- Agenda items: for each - background (2-3 sentences), discussion summary, RESOLVED clause
- Resolutions numbered: BR-<year>-<nn>
- Signature block: chair + secretary (or all directors for written consent)
```

Resolutions are verbatim and self-contained - a reader should not need the discussion to understand what was authorized, by whom, and within what limits.

### Step 4: Cap Table Hygiene

- Reconcile the cap table to source documents: every line traces to a signed instrument (SPA, SAFE, option grant) and its board approval.
- Flag untraceable lines as `[NO SOURCE DOCUMENT]`.
- Show fully-diluted view including pool, SAFEs/converts at stated caps, and warrants.

### Step 5: Output

Deliver requested documents as markdown (or via `xlsx-author` for registers when a spreadsheet is requested), plus an updated corporate records index entry for each new document.
