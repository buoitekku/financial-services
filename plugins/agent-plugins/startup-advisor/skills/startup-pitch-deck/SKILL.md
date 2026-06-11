---
name: startup-pitch-deck
description: Create an investor pitch deck for a startup fundraise - narrative arc, slide-by-slide structure, metrics presentation, and ask/use-of-funds. Distinct from the investment-banking pitch-deck skill; this is the founder-side fundraising deck. Triggers on "pitch deck", "investor deck", "fundraising deck", "seed deck", or "deck for investors".
---

# Startup Pitch Deck

## Workflow

### Step 1: Fundraise Context

- **Round**: pre-seed / seed / Series A+ - expectations shift from vision to evidence as rounds progress
- **Ask**: amount, instrument (SAFE/priced), and what milestones it buys
- **Audience**: cold outreach deck (self-explanatory) vs. meeting deck (talk track support) - state which is being built
- **Inputs**: traction data and plan (pull from `growth-plan` if available), cap table basics from `corporate-records`

### Step 2: Narrative Arc

Before any slides, write the story in 5 sentences: problem → why now → solution → evidence it works → why this team wins. Every slide must serve this arc; cut slides that don't.

### Step 3: Slide Structure (10-14 slides)

| # | Slide | Must answer |
|---|---|---|
| 1 | Title | company, one-line description, round |
| 2 | Problem | who hurts, how badly, what they pay today |
| 3 | Solution | what you do, in the customer's words |
| 4 | Why now | the shift that makes this possible/urgent |
| 5 | Product | how it works - one screenshot beats four diagrams |
| 6 | Traction | the chart that goes up; cohorts/retention if strong |
| 7 | Business model | who pays, how much, gross margin |
| 8 | Market | bottom-up TAM/SAM/SOM with stated assumptions |
| 9 | Competition | honest 2x2 or feature table; name real competitors |
| 10 | Go-to-market | the repeatable motion, with CAC/payback if known |
| 11 | Team | why these people for this problem |
| 12 | Financials & plan | 4-8 quarter summary from the growth model |
| 13 | Ask | amount, milestones it funds, use of funds split |
| 14 | Appendix | detail held back for Q&A |

### Step 4: Numbers Discipline

- Every metric states its definition and period; "ARR" computed from one big month is `[MISLEADING]` - flag and fix.
- Traction numbers must tie to the growth model; investors will diligence them against the data room (`data-room`).
- No unsourced market sizes - cite the source or build bottom-up.

### Step 5: Output

Draft slide-by-slide content as markdown (headline + bullets + data per slide). When a PowerPoint file is requested, render with `pptx-author`. Always end with a "weakest slide" note - the one an investor will attack first - and a suggested fix.
