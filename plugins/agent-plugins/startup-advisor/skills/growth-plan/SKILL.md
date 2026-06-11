---
name: growth-plan
description: Build a growth and operating plan for a startup - market sizing, growth model with driver-based targets, KPI tree, OKRs, hiring plan, and runway view. Use for annual/quarterly planning or board and investor discussions. Triggers on "growth plan", "operating plan", "OKRs", "KPI tree", "hiring plan", or "plan for next year".
---

# Growth Plan

## Workflow

### Step 1: Baseline

Gather current state - mark anything estimated as `[ESTIMATE]`:
- **Traction**: revenue/ARR, customers, growth rate (MoM/YoY), retention or churn, pipeline
- **Unit economics**: CAC, payback, gross margin, LTV (state the formula used)
- **Resources**: cash, monthly burn, runway, headcount by function
- **Stage and motion**: PLG, sales-led, marketplace - drivers differ

### Step 2: Growth Model

Build a driver-based model, not a top-down wish:

```
New revenue = leads x conversion x ACV          (sales-led)
            = signups x activation x paid conv x ARPU   (PLG)
Net revenue = new + expansion - churn
```

- Project 4-8 quarters. Every target traces to a driver assumption someone owns.
- Three cases: **base**, **upside**, **downside** - downside must keep runway > 12 months or state the explicit fundraise/cut trigger.
- Sanity-check against the baseline: a step-change in a driver needs a named initiative that causes it.

### Step 3: KPI Tree

One north-star metric, decomposed into 3-5 input metrics per team. For each KPI: definition (exact formula and source system), current value, target, owner. Reject vanity metrics - every KPI must be one the owning team can actually move.

### Step 4: OKRs

Per quarter, max 3 objectives with 2-4 key results each:
- KRs are measurable outcomes from the KPI tree, not task lists.
- Each KR links to the growth-model driver it moves.

### Step 5: Resourcing & Runway

- Hiring plan by quarter: role, function, trigger condition ("hire 2nd AE when pipeline > 4x quota"), fully-loaded cost.
- Updated burn and runway under each case; flag the month runway crosses 12 and 6 months.

### Output

Deliver: growth model summary (table per quarter per case), KPI tree, OKR sheet, hiring plan, and a one-page narrative connecting them. Use `xlsx-author` when a live spreadsheet model is requested. This plan feeds the "traction & plan" section of `startup-pitch-deck`.
