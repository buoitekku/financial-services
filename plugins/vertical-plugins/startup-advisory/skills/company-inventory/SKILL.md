---
name: company-inventory
description: Kickoff inventory of a company's documentation - scan the provided folder(s), classify every document, build an inventory register, flag gaps and inconsistencies, and propose a prioritized action plan. Run this first, before drafting anything. Triggers on "kickoff", "inventory", "review my documents", "what do we have", "where do we start", or "audit my folder".
---

# Company Inventory

Run this skill **first**, before any drafting skill. Its output feeds `corporate-records`, `sop-builder`, `audit-readiness`, `data-room`, `growth-plan`, and `startup-pitch-deck`.

## Workflow

### Step 1: Scan

Walk the provided folder(s) recursively. For every file capture: path, type (contract, policy, board document, financials, research, deck, brand asset, other), date if determinable, and a one-line content summary. Read documents - do not classify by filename alone. Note brand assets (`brand/`, logos) and PPTX templates (`templates/`) separately; later rendering steps use them.

### Step 2: Classify Against the Standard Map

Sort findings into the data-room categories (corporate, financials, tax, material contracts, team, IP, compliance, commercial, insurance) plus two extras: **operating procedures** and **plans & decks**. One inventory row per document:

| Ref | Document | Category | Date | Status (current / stale / draft / duplicate) | Notes |
|---|---|---|---|---|---|

### Step 3: Gaps and Inconsistencies

- **Gaps**: for the company's legal form and stage, list documents that should exist but do not (e.g. no board resolutions register, no ESOP plan despite granted options). Severity High/Medium/Low.
- **Inconsistencies**: same fact stated differently across documents (cap table vs. deck, revenue in report vs. model) - mark `[INCONSISTENT]` with both sources cited.
- **Stale**: documents older than their review cycle or superseded by events.
- Mark anything you could not open or interpret as `[UNREADABLE]` rather than guessing.

### Step 4: Proposed Action Plan

Translate findings into a prioritized plan, each item mapped to the skill that executes it:

| # | Action | Skill | Severity | Depends on |
|---|---|---|---|---|

Ordering rule: constitutive/corporate gaps (`corporate-records`) before procedures (`sop-builder`), before readiness packs (`audit-readiness`, `data-room`), before plans and decks (`growth-plan`, `startup-pitch-deck`).

### Output

Deliver: the inventory register, the gap/inconsistency list, and the action plan - then **stop for the founder's review**. Do not start executing the plan until the founder confirms priorities.
