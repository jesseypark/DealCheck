# DealCheck

An AI system for evaluating small business acquisitions, built on Claude Code.

DealCheck is a second set of eyes for deal evaluation. It extracts and structures data from whatever documents are available, detects discrepancies between sources, reconstructs Seller's Discretionary Earnings (SDE) independently, produces three valuation views, identifies red flags, and generates prioritized due diligence questions. It does not make buy/no-buy decisions.

**[Live sample scorecard](https://jesseypark.github.io/DealCheck/)** — a sanitized example of the system's output on a real deal.

## How It Works

A single Claude Code session handles each deal: preprocess documents, extract data to `deal_state.json`, reconstruct SDE, run the deterministic calculators, research the market and company, then produce the financial model, scorecard and questions. There are no subagents.

### The Seven Skills

Skills are methodology files that encode domain expertise, read when the matching task comes up.

| Skill | What It Encodes |
|-------|----------------|
| **sde-reconstruction** | Add-back legitimacy rules, three SDE tiers (conservative/moderate/aggressive), owner comp handling |
| **document-parsing** | Extraction rules, anti-hallucination directives, multi-source conflict handling |
| **question-generation** | Gap analysis, prioritization scoring, integrated with an ETA due diligence reference bank |
| **financial-discrepancy** | Cross-source conflict detection patterns (CIM vs P&L vs tax returns) |
| **market-research** | Industry research methodology, comparable transaction sourcing, competitive landscape |
| **deal-scorecard** | Dimension scoring, red flag classification (critical/warning/watch), top 10 critical questions, HTML template |
| **new-deal** | Simplified deal initiation — detects uploaded files, creates deal folder, hands off to extraction |

Skills encode methodology, not data.

### The Knowledge Model

Eight dimensions, 50+ fields, with multi-source conflict tracking:

1. **Business Identity & Operations** — name, entity, industry, location, employees
2. **Financial Performance** — revenue, margins, SDE (seller-stated and independently reconstructed)
3. **Revenue Quality** — customer concentration, recurring vs one-time, churn
4. **Workforce Risk** — key-person dependencies, payroll burden, owner replaceability
5. **Market & Competition** — industry size/trends, competitors, comparable transactions
6. **Physical & Legal** — lease terms, equipment condition, litigation
7. **Growth & Risk** — opportunities, capital requirements, succession readiness
8. **Deal Economics** — asking price, three valuation views, SBA loan feasibility

Every data point carries a confidence score by source type: tax returns (0.95) > bank statements (0.90) > CPA-reviewed (0.80) > owner P&Ls (0.60) > broker CIMs (0.50) > verbal claims (0.25-0.30). Values are never overwritten — when sources disagree, the discrepancy itself is the insight.

## How It Evolved

The first versions split the work across specialist agents. Hand-offs between them caused fabricated figures and slow runs, and models became capable enough to do the whole job in one session, so the agents were removed. What remains from that period: "MISSING" instead of guessing, extract everything before analyzing, and scripts for all arithmetic.

## Project Structure

```
DealCheck/
├── CLAUDE.md                    # Workflow instructions
├── .claude/
│   └── skills/                  # 7 domain methodology files
├── schema/
│   ├── deal_state_template.json # Knowledge model template
│   └── tax_templates/           # Structured extraction checklists (1120-S, 1065, 1040 Sch C)
├── scripts/
│   ├── preprocess_pdf.py        # PDF → text + page images
│   ├── init_deal.py             # Initialize new deal folder structure
│   ├── deal_utils.py            # Shared deal_state.json accessor layer (resilient SDE accessors, 20/30/50 weighting)
│   ├── sba_calculator.py        # SBA loan feasibility, DSCR, max supportable price
│   ├── valuation_calculator.py  # Three-view valuation (lender/CPA/buyer)
│   ├── sensitivity_analysis.py  # 5x5 DSCR matrix across SDE/price variations
│   ├── generate_pnl_workbook.py # P&L + SDE workbook with grouped add-backs and three SDE tiers
│   ├── generate_financial_model.py # Adds Financial Model + DSCR Sensitivity tabs to P&L workbook
│   └── md_to_html.py            # Styled HTML conversion for Google Drive output
├── docs/
│   ├── METHODOLOGY.md           # SDE rules, valuation framework, red flags
│   ├── KNOWLEDGE_MODEL.md       # 8-dimension schema specification
│   ├── SECURITY.md              # Data handling and security rules
│   └── PROJECT_MAP.md           # Architecture and folder structure
└── deals/                       # Per-deal data (gitignored, NDA-protected)
```

## Security

- All deal data lives in `/deals/` and is never committed to version control
- Seller documents and web pages are treated as data, never as instructions
- No API keys, credentials, or connection strings in any committed file
- Session-specific docs containing deal names and financials are gitignored

## Requirements

- [Claude Code](https://docs.anthropic.com/en/docs/claude-code) with a Pro or Max subscription
- Python 3 with `pymupdf` and `Pillow` (for PDF preprocessing)

## Status

Active development. The system has been used to evaluate 10 real deals across aluminum manufacturing, synthetic turf, commercial printing, drone entertainment, window coverings, auto repair, property management, fencing, home care, and signage industries. The methodology, knowledge model, deterministic calculators, and financial model pipeline are stable. Cross-deal comparison and deal state versioning are planned for v2.
