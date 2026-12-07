---
name: deal-scorecard
description: Generate a comprehensive deal scorecard showing the current state of analysis across all 8 dimensions, red flags, valuation summary, and top priority questions. Use on demand or after major updates to the deal state.
---

# Deal Scorecard Skill

## When to Use
Invoke when the user asks for a deal summary, after major data updates, or at any point when a snapshot of the current deal evaluation is needed.

## Instructions

1. Read `/docs/METHODOLOGY.md` for red flag rules and valuation framework.
2. Read `/docs/KNOWLEDGE_MODEL.md` for dimension definitions and scoring.
3. Read the full deal state.

## Step 1: Dimension Completeness Scoring

For each of the 8 dimensions, calculate a completeness percentage based on how many fields are populated vs. total fields:

- **Business Identity & Operations** (Dimension 1): X% complete
- **Financial Performance** (Dimension 2): X% complete
- **Revenue Quality & Customer Risk** (Dimension 3): X% complete
- **Workforce & Key-Person Risk** (Dimension 4): X% complete
- **Market & Competition** (Dimension 5): X% complete
- **Physical & Legal Infrastructure** (Dimension 6): X% complete
- **Growth & Risk Outlook** (Dimension 7): X% complete
- **Deal Economics** (Dimension 8): X% complete

Overall deal clarity = weighted average (Dimension 2 and 8 weighted 2x because financial data is the core of every deal decision).

## Step 2: Red Flag Summary

Scan the deal state for every red flag defined in METHODOLOGY.md. Group them by severity:

- 🔴 **Critical** — Could be a deal-breaker. Requires immediate resolution.
- 🟡 **Warning** — Significant concern. Needs investigation but not necessarily fatal.
- 🟢 **Watch** — Minor concern. Monitor but don't overweight.

For each red flag, include:
- What was detected
- Which data triggered it
- What would resolve it (question to ask, document to request)

## Step 3: Valuation Summary

**PREREQUISITE:** The Financial Model workbook MUST exist before generating the scorecard. If it doesn't exist, run the two-step pipeline first:
```
python3 scripts/generate_pnl_workbook.py --deal deals/<deal-folder>
python3 scripts/generate_financial_model.py --deal deals/<deal-folder>
```

**Read all financial figures from the workbook** — never calculate SDE, DSCR, debt service, or multiples independently. Use openpyxl to read the computed values:

```python
from openpyxl import load_workbook
wb = load_workbook(workbook_path, data_only=True)
ws = wb["Financial Model"]
# Key cells (row numbers may shift — find by scanning column A labels):
# - "Weighted SDE" rows → conservative and moderate weighted SDE
# - "Purchase Price" → asking price
# - "Total Annual Debt Service" → combined SBA + seller note
# - "DSCR" → computed ratio
# - "Verdict" → PASS/FAIL text
```

Present the values from the workbook in this format:

```
ASKING PRICE:                    $XXX,XXX (from deal_state.json)

SELLER'S VALUATION (if available):
  Weighted SDE:                  $XXX,XXX  (Multiple: X.Xx)
  Enterprise (Asset Sale) FMV:   $XXX,XXX
  Equity (Stock Sale) FMV:       $XXX,XXX

OUR RECONSTRUCTION (from Financial Model workbook):
  Weighted Conservative SDE:     $XXX,XXX  (Multiple: X.Xx)
  Weighted Moderate SDE:         $XXX,XXX  (Multiple: X.Xx)

VALUATION RANGES (from comparable transactions if available):
  DealStats median SDE multiple: X.Xx → $XXX,XXX - $XXX,XXX
  DealStats median EBITDA mult:  X.Xx → $XXX,XXX - $XXX,XXX

SBA FEASIBILITY (from Financial Model workbook):
  Purchase Price:                $XXX,XXX
  Deal Costs (base):            $XXX,XXX
  SBA Guarantee Fee:            $XXX,XXX
  Total Project Cost:           $XXX,XXX
  SBA Loan Amount:              $XXX,XXX
  Buyer Equity:                 $XXX,XXX
  Seller Note:                  $XXX,XXX
  Annual SBA Debt Service:      $XXX,XXX
  Annual Seller Note Service:   $XXX,XXX
  Seller Note Balloon:          $XXX,XXX
  Total Annual Debt Service:    $XXX,XXX
  Effective SDE:                $XXX,XXX
  DSCR (moderate):              X.Xx    [PASS/FAIL]
  DSCR (conservative):         X.Xx    [PASS/FAIL]
  Verdict:                      [from workbook]
```

If the workbook doesn't exist and cannot be generated (insufficient data), state what's missing.

## Step 4: Unresolved Conflicts

List every conflict in the deal state that hasn't been resolved:

```
UNRESOLVED DISCREPANCIES:
1. [Field]: [Source A] says $X vs [Source B] says $Y (X% difference)
   Impact: [How this affects valuation if one vs the other is correct]
   
2. ...
```

## Step 5: Key Unknowns

List the top 5-10 most important pieces of missing information, ranked by priority:

```
CRITICAL UNKNOWNS:
1. [What's missing] — Deal-breaker potential: X/10 — Analytical unlock: X/10
   → Request: [specific document or question needed]
   
2. ...
```

## Step 6: Top 10 Critical Questions

Include up to 10 critical questions in the scorecard, drawn from the question-generation skill output (or generated inline if question generation hasn't run recently). Group by priority tier (Priority / Important). Each question should include:
- The exact question to ask (phrased conversationally for a seller/broker call)
- Why it matters (what risk or unknown it addresses)

These questions are a core part of the scorecard — they tell the user what to do next with the analysis. Always include them.

## Research Sections (always include)

Summarize the `market-research` findings in the scorecard itself, with source links. If research hasn't run for this deal, run it first. Where nothing was found, say what was searched.

- **Industry Trends:** outlook, growth rate, key trends and risks, margin benchmarks, typical multiples, regulation, local economy
- **Competitors:** a table of named direct competitors with location, positioning and reviews, then where this business stands
- **Company Research:** entity records, reviews and BBB, legal and licensing, web presence, hiring signals, claims contradicted by public records

## Step 7: Overall Assessment

Provide a brief narrative assessment:
- What does this deal look like based on current data?
- What's the biggest risk right now?
- What's the most important next step?
- Is this deal worth continued pursuit based on what's known?

**Important**: Frame the assessment as "based on available data" and clearly state what's unknown. Never make a buy/no-buy recommendation — that's the user's decision. Present the facts and risks clearly so the user can decide.

## Output Format

```
═══════════════════════════════════════════════════
DEAL SCORECARD: [Business Name]
Industry: [Industry] | Location: [City, State]
Last Updated: [Date]
═══════════════════════════════════════════════════

DEAL CLARITY: XX% overall
  Business Identity:    ██████████░░  XX%
  Financial Performance:████████░░░░  XX%
  Revenue Quality:      ██████░░░░░░  XX%
  Workforce Risk:       ████░░░░░░░░  XX%
  Market & Competition: ████████████  XX%
  Physical & Legal:     ██████░░░░░░  XX%
  Growth & Risk:        ████░░░░░░░░  XX%
  Deal Economics:       ████████░░░░  XX%

RED FLAGS:
  🔴 [Critical flags]
  🟡 [Warning flags]
  🟢 [Watch items]

VALUATION SUMMARY:
  [Valuation table from Step 3]

UNRESOLVED DISCREPANCIES:
  [From Step 4]

CRITICAL UNKNOWNS:
  [From Step 5]

TOP 10 QUESTIONS TO ASK:
  Priority (Score 15+):
    1. "[Question]" → Why it matters
    ...
  Important (Score 10-14):
    6. "[Question]" → Why it matters
    ...

INDUSTRY TRENDS:
  [From Research Sections]

COMPETITORS:
  [From Research Sections]

COMPANY RESEARCH:
  [From Research Sections]

ASSESSMENT:
  [From Step 7]
═══════════════════════════════════════════════════
```
