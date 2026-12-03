# Financial Model Skill

Builds a complete, institutional-quality financial model from company documents.
Every value is formula-linked. Zero hardcoded calculations. Every sheet talks to every other sheet.

---

## Model Architecture — 19 Sheets (in print order)

Per CFI guidelines: present Cover → Dashboard → Assumptions first, then supporting schedules.

```
Tab 01: Cover          — Company profile, TOC, model checks
Tab 02: Dashboard      — Key outputs, charts, KPI summary
Tab 03: Assumptions    — ALL drivers and inputs (single source of truth)
Tab 04: Historicals    — Raw historical data extracted from documents
Tab 05: IncStmt        — Income Statement (3–5 years hist + 5 years proj)
Tab 06: BalSheet       — Balance Sheet (linked to all schedules)
Tab 07: CashFlow       — Cash Flow Statement (indirect method)
Tab 08: DebtSched      — Debt Schedule (corkscrew per tranche)
Tab 09: DepnSched      — Depreciation Schedule (waterfall for new assets)
Tab 10: WCSchedule     — Working Capital Schedule (DSO/DPO/DIO driven)
Tab 11: WACC           — WACC + Beta calculation (CAPM) + beta helper
Tab 12: RatioAnalysis  — Liquidity, profitability, leverage, efficiency ratios
Tab 13: DCF            — Discounted Cash Flow (FCFF, Gordon Growth + Exit Multiple)
Tab 14: Sensitivity    — Sensitivity tables + Tornado chart (WACC vs growth, margin vs revenue)
Tab 15: MonteCarlo     — Monte Carlo simulation (1,000–10,000 iterations, confidence intervals)
Tab 16: ScenarioPlan   — Best/Base/Worst scenarios with probability weights + decision tree
Tab 17: FootballField  — Football field chart (all valuation methods incl. Monte Carlo P50)
Tab 18: CompsAnalysis  — Comparable company analysis (EV/EBITDA, P/E, EV/Revenue)
Tab 19: OnePager       — Single-page executive summary, all green links
```

### Model Type Variants
Select the appropriate build depth based on context:

| Model Type        | Primary Use                          | Key Extra Tabs                     |
|-------------------|--------------------------------------|------------------------------------|
| Corporate DCF     | Mature / growth company valuation    | All 19 tabs (default)              |
| Project Finance   | Infrastructure, real estate, energy  | Add: ProjectCF, DSCRSchedule       |
| M&A / Acquisition | Synergy modeling, accretion/dilution | Add: SynergyModel, AccDilution     |
| LBO               | Leveraged buyout, IRR/MOIC returns   | Add: LBOReturns, DebtCapacity      |

Supporting tabs for Project Finance, M&A, and LBO are appended after Tab 19.

---

## Phase 1 — Document Extraction

Before building anything, extract all available data from uploaded documents.

### What to look for
- **Income Statement**: Revenue, COGS, Gross Profit, SG&A, EBITDA, D&A, EBIT, Interest, Tax, Net Income
- **Balance Sheet**: Cash, AR, Inventory, PP&E, Goodwill, AP, Debt (ST + LT), Equity
- **Cash Flow Statement**: CFO, CFI, CFF, CapEx, D&A, Working Capital changes
- **Footnotes**: Debt terms, interest rates, maturity, lease commitments, contingencies
- **MD&A**: Management commentary on growth drivers, margins, guidance
- **Earnings calls**: Guidance ranges, management tone, KPI targets
- **Segment data**: Revenue and EBITDA by segment if available

### Extraction rules
- Tag every number with its source: "Source: Company 10-K FY2024, p.45"
- Flag any numbers that appear inconsistent across documents
- Minimum 3 years of historical data required; 5 years preferred
- If a line item is missing, note it as "N/A – not disclosed" — never estimate without flagging

---

## Phase 2 — CFI Design Principles (from CFI Financial Modeling Guide, 2025)

### Model design order (solve backward from outputs)
1. Define the Dashboard/outputs first — what decisions does this model inform?
2. Identify key DRIVERS — volatile inputs with high model impact (revenue growth, EBITDA margin)
3. Group remaining inputs on the Assumptions sheet
4. Build supporting schedules feeding into 3-statement model
5. Layer valuation outputs (DCF, Comps, Football Field) on top

### Color coding (industry-standard, CFI p.83)
- **Blue text (RGB 0,0,255)**: Hardcoded inputs — numbers users will change
- **Black text (RGB 0,0,0)**: ALL formulas and cross-sheet calculations
- **Green text (RGB 0,128,0)**: Links pulling from another worksheet in same workbook
- **Red text (RGB 255,0,0)**: External links to other files
- **Yellow fill (RGB 255,255,0)**: Key assumption cells needing attention

```python
from openpyxl.styles import Font, PatternFill

# Input cell (blue — hardcoded)
def input_cell(ws, cell, value, comment=None):
    ws[cell] = value
    ws[cell].font = Font(name="Calibri", size=10, color="0000FF")
    if comment:
        from openpyxl.comments import Comment
        ws[cell].comment = Comment(comment, "Model")

# Formula cell (black — calculated)
def formula_cell(ws, cell, formula):
    ws[cell] = formula
    ws[cell].font = Font(name="Calibri", size=10, color="000000")

# Cross-sheet link (green)
def link_cell(ws, cell, formula):
    ws[cell] = formula
    ws[cell].font = Font(name="Calibri", size=10, color="008000")
```

### Number formatting (CFI p.78–81)
```python
# All formats use semicolons: positive ; negative ; zero ; text
# Zeros display as "-", negatives in brackets (NOT minus signs)

FMT_USD     = '#,##0;(#,##0);"-"'          # USD no decimals
FMT_USD1    = '#,##0.0;(#,##0.0);"-"'      # USD 1 decimal
FMT_PCT     = '0.0%;(0.0%);"-"'            # Percentage 1dp
FMT_MULT    = '0.0x;(0.0x);"-"'            # Multiples (EV/EBITDA)
FMT_TURNS   = '0.0x;(0.0x);"-"'            # Turnover ratios
FMT_DAYS    = '#,##0.0;(#,##0.0);"-"'      # Days (DSO/DPO)
FMT_YEAR    = '@'                           # Year as text string (never "2,024")
```

### Formula construction rules (CFI p.107–109)
- EVERY calculation must be an Excel formula — never Python-calculated hardcodes
- Each assumption entered ONCE on Assumptions sheet; all other sheets reference it
- All cross-sheet references use format: `='SheetName'!CellRef`
- Division always guarded: `=IF(denominator=0,"-",numerator/denominator)`
- No circular references unless intentional (revolver/interest) with iterative calc on

### Corkscrew structure (CFI p.62–68) — use for all rolling balances
```
Opening Balance  →  [formula linking prior period closing]
+ Additions      →  [formula from source schedule]
- Reductions     →  [formula from source schedule]
= Closing Balance →  [=Opening + Additions - Reductions]
```
Use for: Debt, PP&E, Retained Earnings, Cash, Working Capital items

### Waterfall structure (CFI p.65–67) — use for depreciation of new assets
```
     | Yr1     | Yr2     | Yr3     | Yr4     | Yr5
2024 | 50%     | 100%    | 100%    | 100%    | 100%
2025 |  -      | 50%     | 100%    | 100%    | 100%
2026 |  -      |  -      | 50%     | 100%    | 100%
```
New CapEx row added each projection year; depreciation flows diagonally.

### Sign Convention Reference Table (mandatory — apply consistently across all tabs)

| Statement | Line Item | Sign Convention | Reason |
|-----------|-----------|-----------------|--------|
| CFO | D&A add-back | **Positive** | Non-cash charge added back |
| CFO | SBC add-back | **Positive** | Non-cash charge added back |
| CFO | ΔAR (increase) | **Negative** | Use of cash (more owed to company) |
| CFO | ΔInventory (increase) | **Negative** | Use of cash |
| CFO | ΔAP (increase) | **Positive** | Source of cash (company owes more) |
| CFI | CapEx | **Negative** | Cash outflow |
| CFI | Asset disposals | **Positive** | Cash inflow |
| CFF | Debt issuance | **Positive** | Cash inflow |
| CFF | Debt repayments | **Negative** | Cash outflow |
| CFF | Dividends paid | **Negative** | Cash outflow |
| CFF | Equity issuance | **Positive** | Cash inflow |
| BS | Assets | **Positive** | Owned by company |
| BS | Liabilities | **Positive** (balance as positive, subtract to check) | Owed by company |

Mnemonic: **sources of cash = positive; uses of cash = negative**.
Any deviation from this table must be flagged with a comment on the cell.

---

## Phase 2b — Environment Detection: Office JS vs Python/openpyxl

Before writing any cell, determine which environment is active. The model build differs materially.

### Decision rule
```
If running inside Excel via Office Add-in (Office JS):
  → Use Office JS API directly. Excel computes formulas natively. No recalc.py needed.

If generating a standalone .xlsx file (most common — CLI, Claude.ai, Cowork):
  → Use Python/openpyxl. Write formula strings, then run recalc.py before delivery.
```

### Office JS pattern (Add-in environment)
```javascript
// Correct: write formula strings via Office JS
await Excel.run(async (context) => {
  const ws = context.workbook.worksheets.getItem("IncStmt");
  const range = ws.getRange("D15");
  range.formulas = [["=D14*(1+'Assumptions'!$B$5)"]];   // formula string
  // NEVER use range.values for derived cells — that hardcodes the result
  await context.sync();
});

// ⚠\u{fe0f} MERGED CELL PITFALL — Office JS specific:
// Do NOT call .merge() then immediately set .values on the merged range.
// The range still reports pre-merge dimensions → throws InvalidArgument.
// CORRECT sequence:
const titleRange = ws.getRange("A1");
titleRange.values = [["INCOME STATEMENT"]];   // 1. Write to top-left cell ONLY
await context.sync();
const mergeRange = ws.getRange("A1:G1");
mergeRange.merge();                           // 2. Then merge
mergeRange.format.fill.color = "#1F4E79";     // 3. Then format
await context.sync();
```

### Python/openpyxl pattern (standalone .xlsx — default)
```python
# Correct: write formula strings, never pre-computed values
ws["D15"] = "=D14*(1+'Assumptions'!$B$5)"    # formula string ✓
ws["D15"] = 12500                             # hardcoded result ✗ — breaks scenarios

# Why this matters: the model must flex when scenario toggle changes.
# Python-computed hardcodes break every downstream integrity check silently.
# If you find yourself computing a number in Python and writing the result — STOP.
# Write the Excel formula instead.
```

### Environment checklist
- [ ] Identified whether delivery target is Office JS Add-in or standalone .xlsx
- [ ] All derived cells use formula strings — no pre-computed values
- [ ] If Office JS: merged cell write order followed (value → merge → format)
- [ ] If openpyxl: recalc.py run before delivery

---

## Phase 2c — Step-by-Step User Confirmation Checkpoints

For complex or multi-day model builds, confirm with the user at each major milestone before proceeding.
This catches errors early and avoids rebuilding large sections.

**Checkpoint 1 — After document extraction (Phase 1)**
Show: list of tabs identified, historical periods found, data gaps flagged.
Confirm: "Here's what I extracted — any corrections before I start building?"

**Checkpoint 2 — After Historicals tab populated**
Show: historical IS, BS, CF in tabular form. Display all balance-sheet checks (✓/✗).
Confirm: "Historical data entered. Balance sheet checks pass. Does this match your source?"

**Checkpoint 3 — After Income Statement projections**
Show: projected IS with drivers visible. Display subtotal checks.
Confirm: "Here are the projected P&L numbers — confirm before I build the Balance Sheet."

**Checkpoint 4 — After Balance Sheet built**
Show: BS balance check (Assets = L+E) for every period — must all show ✓.
Confirm: "Balance sheet balances all years. Shall I proceed to Cash Flow?"

**Checkpoint 5 — After Cash Flow Statement built**
Show: cash tie-out check (CF ending cash = BS cash) every period.
Confirm: "Cash ties perfectly. Shall I layer on valuation (DCF, Comps, Monte Carlo)?"

**Checkpoint 6 — After valuation tabs complete**
Show: DCF implied price, Football Field range, Monte Carlo P50.
Confirm: "Here are the valuation outputs — any assumption changes before final delivery?"

> **Rule:** Do NOT populate the entire model end-to-end and present it complete.
> Break at each checkpoint, show the work, catch errors early.

---

## Phase 3 — Tab-by-Tab Build Specifications

### TAB 01: Cover
```
Row 1:  Company name (large, bold, merged cells)
Row 2:  "Financial Model | Prepared by: [User] | Date: [Today]"
Row 3:  "All figures in USD millions unless stated"
Row 5:  TABLE OF CONTENTS (hyperlinks to each tab)
Row 20: MODEL CHECKS (auto-status: Balance Sheet balanced? Revolver within limit? FCF positive?)
Row 30: DISCLAIMER + data sources list
```
Model check formula example:
```python
ws['E22'] = '=IF(BalSheet!B50=0,"✓ Balanced","✗ CHECK BALANCE SHEET")'
ws['E22'].font = Font(color="008000")  # Green if passing
```

### TAB 03: Assumptions (single source of truth)
Structure: two sections — DRIVERS (volatile, high-impact) and INPUTS (stable)

```
SECTION A: REVENUE DRIVERS
  Revenue Growth Rate   FY1–FY5   [blue input per year]
  EBITDA Margin %       FY1–FY5   [blue input per year]
  
SECTION B: COST ASSUMPTIONS
  COGS % of Revenue     [blue]
  SG&A Growth Rate      [blue]
  D&A % of PP&E         [blue]

SECTION C: BALANCE SHEET ASSUMPTIONS
  DSO (Days Sales Outstanding)    [blue]
  DPO (Days Payable Outstanding)  [blue]
  DIO (Days Inventory Outstanding)[blue]
  CapEx % of Revenue              [blue]

SECTION D: DEBT & CAPITAL STRUCTURE
  Debt tranches: principal, rate, maturity  [blue per tranche]
  Revolver limit                            [blue]

SECTION E: WACC INPUTS
  Risk-free rate    [blue — source: 10-yr Treasury]
  Equity risk premium [blue — source: Damodaran]
  Tax rate          [blue — from company filings]
  Target D/E ratio  [blue]

SECTION F: DCF ASSUMPTIONS
  Terminal growth rate    [blue]
  Projection years        [blue]
  WACC (links to WACC tab) [green link]

SECTION G: SCENARIO TOGGLE (CHOOSE / INDEX-MATCH implementation)
  Scenario Selector       [blue dropdown: 1=Bear, 2=Base, 3=Bull]
  
  All scenario-dependent drivers use CHOOSE:
    Revenue Growth FY1  =CHOOSE(ScenarioSelector, Bear_Rev_FY1, Base_Rev_FY1, Bull_Rev_FY1)
    EBITDA Margin       =CHOOSE(ScenarioSelector, Bear_Margin, Base_Margin, Bull_Margin)
    Terminal Growth     =CHOOSE(ScenarioSelector, Bear_TGR, Base_TGR, Bull_TGR)
    WACC                =CHOOSE(ScenarioSelector, Bear_WACC, Base_WACC, Bull_WACC)
  
  Bear/Base/Bull input blocks: each scenario's raw inputs in a side-by-side table (blue).
  The CHOOSE formula pulls the active scenario's column automatically.
  Dashboard and Cover show: =IF(ScenarioSelector=1,"BEAR",IF(ScenarioSelector=2,"BASE","BULL"))
  
  Why CHOOSE over parallel columns: avoids errors from toggling manually;
  single formula change cascades to entire model instantly.

NAMED RANGES (review before populating any linked formula):
  Review Formulas → Name Manager in Excel before writing cross-sheet references.
  Common named ranges to define or check:
    ScenarioSelector   → Assumptions!$B$2  (scenario toggle cell)
    WACC_Output        → WACC!$E$30        (final WACC output)
    TerminalGrowth     → Assumptions!$B$45
    SharesOutstanding  → Assumptions!$B$60
    TaxRate            → Assumptions!$B$15
  
  If template uses named ranges: enter inputs into cells that feed the named ranges,
  not directly into the formula cells. Verify via Name Manager first.
```

### TAB 05: IncStmt (Income Statement)
```
Header row: Historical years (A) + Projected years (E/F)
Units marker: "All figures in USD millions unless stated"

Revenue                          [hist: blue | proj: formula = prior*(1+growth)]
  YoY Growth %                   [formula = (curr-prior)/prior]
COGS                             [formula = Revenue * COGS%]
Gross Profit                     [formula = Revenue - COGS]
Gross Margin %                   [formula = GP/Revenue, IF-guarded]
SG&A                             [hist: blue | proj: formula]
Other OpEx                       [hist: blue | proj: formula]
EBITDA                           [formula = GP - SG&A - Other]
EBITDA Margin %                  [formula = EBITDA/Revenue]
D&A                              [green link → DepnSched closing total]
EBIT                             [formula = EBITDA - D&A]
EBIT Margin %
Interest Expense                 [green link → DebtSched interest total]
EBT                              [formula = EBIT - Interest]
Income Tax                       [formula = EBT * TaxRate, IF(EBT<0,0,...)]
Net Income                       [formula = EBT - Tax]
Net Margin %

MEMO ITEMS:
  CapEx                          [green link → DepnSched CapEx row]
  D&A                            [green link → DepnSched]
  EBITDA-CapEx (FCF proxy)       [formula]
```

### TAB 06: BalSheet (Balance Sheet)
All projection cells must be formula-driven from schedules — zero hardcodes.

```
ASSETS
Current Assets:
  Cash & Equivalents             [green link → CashFlow ending cash]
  Accounts Receivable            [green link → WCSchedule AR]
  Inventory                      [green link → WCSchedule Inventory]
  Other Current Assets           [formula or hist blue]
Total Current Assets             [=SUM(above)]

Non-Current Assets:
  PP&E (Net)                     [green link → DepnSched ending PP&E]
  Goodwill & Intangibles         [hist blue; proj = prior (or amortized)]
  Other Non-Current Assets       [formula or hist blue]
Total Assets                     [=SUM(all assets)]

LIABILITIES
Current Liabilities:
  Accounts Payable               [green link → WCSchedule AP]
  Accrued Expenses               [formula]
  Current Portion of LT Debt     [green link → DebtSched current maturities]
Total Current Liabilities        [=SUM(above)]

Non-Current Liabilities:
  Long-Term Debt                 [green link → DebtSched LT closing balance]
  Deferred Tax Liability         [formula]
Total Liabilities                [=SUM(all liabilities)]

EQUITY
  Common Stock                   [hist blue; proj = prior]
  Retained Earnings              [corkscrew: prior RE + Net Income + SBC - Dividends]
  RE Roll-forward check:         [=IF(ABS(Prior_RE + NI + SBC - Dividends - Ending_RE)<0.01,"✓","✗ RE ERROR")]
  Other Comprehensive Income     [formula or blue]
Total Equity                     [=SUM(equity items)]

Total L+E                        [=Total Liabilities + Total Equity]

CHECK ROW:
  Balance Sheet Check            [=IF(ABS(Total Assets - Total L+E)<0.01,"✓","✗ ERROR")]
```

### TAB 07: CashFlow (Cash Flow Statement — Indirect Method)
```
Net Income                       [green link → IncStmt Net Income]

OPERATING ACTIVITIES:
+ D&A                            [green link → DepnSched]
+ Stock-Based Compensation (SBC) [green link → IncStmt SBC line; non-cash, add back]
+/- Change in AR                 [formula = -(AR_curr - AR_prior)]
+/- Change in Inventory          [formula = -(Inv_curr - Inv_prior)]
+/- Change in AP                 [formula = AP_curr - AP_prior]
+/- Other WC changes             [formula]
= Net Cash from Operations (CFO) [=SUM(above)]

INVESTING ACTIVITIES:
- CapEx                          [green link → DepnSched, shown negative]
+/- Acquisitions/Disposals       [blue input or zero]
= Net Cash from Investing (CFI)  [=SUM(above)]

FINANCING ACTIVITIES:
+ Debt Raised                    [green link → DebtSched new borrowings]
- Debt Repaid                    [green link → DebtSched repayments, negative]
- Dividends Paid                 [blue input]
+/- Other Financing              [blue input or zero]
= Net Cash from Financing (CFF)  [=SUM(above)]

Net Change in Cash               [=CFO + CFI + CFF]
Beginning Cash                   [=prior period Ending Cash (corkscrew)]
Ending Cash                      [=Beginning + Net Change]

CHECK:
  Ending Cash = Balance Sheet Cash?  [=IF(ABS(Ending-BalSheet!Cash)<0.01,"✓","✗")]
```

### TAB 08: DebtSched (Debt Schedule)
One corkscrew block per debt tranche (per CFI p.67–68):

```
For each tranche (Term Loan A, Term Loan B, Senior Notes, Revolver, etc.):

  Principal Balance — Opening     [corkscrew: =prior closing]
  + New Borrowings                [blue input for hist; formula for proj]
  - Scheduled Repayments          [formula = amortization schedule]
  - Optional Prepayments          [blue input]
  = Principal Balance — Closing   [=Opening + Draws - Repayments]

  Interest Rate                   [blue link from Assumptions]
  Average Balance                 [=(Opening + Closing)/2]
  Interest Expense                [=Average Balance * Rate]

REVOLVER (separate corkscrew):
  Cash Available for Revolver     [= CFO + CFI − mandatory debt service]
  Revolver Draw / (Repayment)     [=IF(Cash<0, -Cash, MIN(prior balance, Cash))]
  Revolver Balance — Opening
  + Draws
  - Repayments
  = Revolver Balance — Closing
  Revolver Check: Within Limit?   [=IF(Closing<=Limit,"✓","✗ OVER LIMIT")]

SUMMARY:
  Total Debt                      [=SUM of all closing balances]
  Total Interest Expense          [=SUM of all interest lines → feeds IncStmt]
  Current Portion of LTD          [=next 12 months amortization → feeds BalSheet]
```

### TAB 09: DepnSched (Depreciation Schedule)
Structure: Existing assets (straight-line) + New assets (waterfall per CFI p.65–67)

```
EXISTING ASSET DEPRECIATION:
  Opening PP&E (Gross)            [hist blue; proj = corkscrew]
  Useful Life (years)             [blue input]
  Annual Depreciation             [=Opening Gross / Useful Life]

NEW ASSET DEPRECIATION WATERFALL:
  Columns: Projection years (FY1–FY5+)
  Rows: One row per CapEx vintage
  
  Year of CapEx | CapEx Amount | Per-Year Depr | FY1  | FY2  | FY3  ...
  FY1           | link→CapEx   | =Amt/Life     | 50%  | 100% | 100% ...
  FY2           | link→CapEx   | =Amt/Life     |  -   | 50%  | 100% ...
  FY3           | link→CapEx   | =Amt/Life     |  -   |  -   | 50%  ...
  
  (First year: 50% convention per CFI; full year thereafter)
  
TOTAL DEPRECIATION SUMMARY:
  Existing Asset D&A              [=SUM(existing rows)]
  New Asset D&A                   [=SUM(waterfall diagonal)]
  Total D&A                       [=Existing + New → feeds IncStmt green link]

PP&E ROLLFORWARD (corkscrew):
  Gross PP&E — Opening
  + CapEx                         [blue hist; formula proj = Rev * CapEx%]
  - Disposals                     [blue input]
  = Gross PP&E — Closing
  Accumulated Depreciation        [corkscrew with total D&A]
  Net PP&E                        [=Gross - Accum Depr → feeds BalSheet]
```

### TAB 10: WCSchedule (Working Capital Schedule)
DSO/DPO/DIO-driven — all WC items derived from income statement metrics.

```
INPUTS (from Assumptions tab):
  DSO  Days Sales Outstanding     [green link → Assumptions]
  DPO  Days Payable Outstanding   [green link → Assumptions]
  DIO  Days Inventory Outstanding [green link → Assumptions]

ACCOUNTS RECEIVABLE:
  Revenue                         [green link → IncStmt]
  Ending AR                       [=Revenue / 365 * DSO]
  Change in AR                    [=Curr AR - Prior AR → feeds CashFlow]

INVENTORY:
  COGS                            [green link → IncStmt]
  Ending Inventory                [=COGS / 365 * DIO]
  Change in Inventory             [=Curr Inv - Prior Inv → feeds CashFlow]

ACCOUNTS PAYABLE:
  COGS + SG&A (total purchases)   [green link → IncStmt]
  Ending AP                       [=Purchases / 365 * DPO]
  Change in AP                    [=Curr AP - Prior AP → feeds CashFlow]

NET WORKING CAPITAL:
  Current Assets (excl. cash)     [=AR + Inventory + Other CA]
  Current Liabilities (excl. debt)[=AP + Accruals]
  Net Working Capital             [=CA - CL]
  Change in NWC                   [=Curr NWC - Prior NWC]
  Cash from WC                    [=-Change in NWC → feeds CashFlow]
```

### TAB 10b: NOLSchedule (Net Operating Loss Schedule — include when company has losses or NOL carryforwards)

When a company has prior-year losses, a Net Operating Loss schedule is required to correctly
calculate taxes and Deferred Tax Assets (DTA). Include this tab whenever: (a) the company has
reported any EBT < 0 in historical periods, (b) the model projects any year with negative EBT,
or (c) prior NOL carryforwards are disclosed in filings (footnote: "Net Operating Loss").

Per IRS rules post-Tax Cuts and Jobs Act (2017): NOL utilization capped at 80% of taxable income per year. NOLs generated after 2017 carry forward indefinitely (no 20-year expiry).

```
SECTION A: NOL ROLL-FORWARD (corkscrew per year)
  Beginning NOL Balance           [Year 1 / formation: = 0 (new business starts clean)
                                   OR = prior NOL from filings if historical balance exists — BLUE]
  + NOL Generated (if EBT < 0)   [=IF(EBT<0, ABS(EBT), 0)]
  - NOL Utilized (if EBT > 0)    [=MIN(Beginning_NOL, EBT*0.80)  ← 80% cap post-2017]
  = Ending NOL Balance            [=Beginning + Generated - Utilized]
  
  NOTE: Beginning NOL (Year 1) = 0 for new businesses; never initialize as negative.
  NOL Generated only when EBT < 0. NOL Utilized only when EBT > 0.
  NOL balance is non-negative at all times.

SECTION B: TAX CALCULATION (feeds IncStmt)
  EBT                             [green link → IncStmt EBT]
  Taxable Income After NOL        [=MAX(0, EBT - NOL_Utilized)]
  Income Tax Expense              [=IF(Taxable_Income>0, Taxable_Income*TaxRate, 0)]
  Effective Tax Rate              [=IFERROR(Tax/EBT, "-")]
  
  CRITICAL: Tax expense = 0 when taxable income ≤ 0. Never negative tax.

SECTION C: DEFERRED TAX ASSET (DTA) — feeds BalSheet
  DTA                             [=Ending_NOL_Balance * TaxRate]
  Change in DTA                   [=DTA_curr - DTA_prior → feeds CashFlow as non-cash item]
  
  BalSheet DTA (under Non-Current Assets): [green link → NOLSchedule DTA]
  DTA ties to BS check: NOLSchedule DTA = BS Deferred Tax Asset (must = 0)

INTEGRITY CHECKS (add to Checks or bottom of NOLSchedule):
  NOL utilization ≤ 80% of EBT:  [=IF(NOL_Utilized <= EBT*0.80,"✓","✗ EXCEEDS 80% CAP")]
  NOL balance non-negative:       [=IF(Ending_NOL>=0,"✓","✗ NEGATIVE NOL")]
  NOL generated only when EBT<0: [=IF(OR(EBT<0, Generated=0),"✓","✗ NOL ON POSITIVE EBT")]
  DTA ties to BS:                 [=IF(ABS(NOLSchedule_DTA - BalSheet_DTA)<0.01,"✓","✗")]
```

Add "NOLSchedule" to TAB_ORDER in Phase 4 and TAB_COLORS (use amber `"FFC000"` — same as other supporting schedules). Add to required sheets list in Phase 14 structural checks when NOL is present.

### TAB 11: WACC (WACC + Beta Calculation)

```
STEP 1: BETA CALCULATION
  Source beta (comparable companies or regression)  [blue — 5Y monthly vs index]
  Number of comps used                              [blue]
  Average Raw Beta                                  [=AVERAGE(comp betas)]
  
  Unlevered Beta (Hamada equation):
  βu = βL / (1 + (1-t) * (D/E))
  
  For each comp:
  | Company | Raw β | D/E  | Tax | Unlevered β |
  | Comp 1  | 1.20  | 0.45 | 25% | =B/(1+(1-t)*D/E) |
  
  Average Unlevered Beta          [=AVERAGE(unlevered betas)]
  
  Relevered Beta for Target:
  βL = βu * (1 + (1-t) * D/E_target)
  D/E Target                      [green link → Assumptions D/E ratio]
  Tax Rate                        [green link → Assumptions]
  Relevered Beta                  [=βu*(1+(1-TaxRate)*D_E_target)]

STEP 2: COST OF EQUITY (CAPM)
  Risk-Free Rate (Rf)             [green link → Assumptions; source: 10-yr Treasury]
  Equity Risk Premium (ERP)       [green link → Assumptions; source: Damodaran]
  Beta (Relevered)                [green link → above]
  Cost of Equity (Ke)             [=Rf + Beta*ERP]

STEP 3: COST OF DEBT
  Pre-Tax Cost of Debt (Kd)       [=SUMPRODUCT(debt*rate)/total debt OR blue input]
  Tax Rate                        [green link → Assumptions]
  After-Tax Cost of Debt          [=Kd*(1-TaxRate)]

STEP 4: CAPITAL STRUCTURE WEIGHTS
  Market Cap (Equity)             [blue input — shares * price]
  Total Debt                      [green link → DebtSched total debt]
  Total Capital                   [=Market Cap + Total Debt]
  Weight of Equity (We)           [=Market Cap / Total Capital]
  Weight of Debt (Wd)             [=Total Debt / Total Capital]

STEP 5: WACC
  WACC  [= We*Ke + Wd*Kd*(1-TaxRate)]
  
  WACC Range (for sensitivity):
  Bear WACC  [=WACC+1%]
  Base WACC  [=WACC]
  Bull WACC  [=WACC-1%]
```

```python
# Beta calculation helper (sourced from dcf_model.py)
def calculate_beta(stock_returns: list[float], market_returns: list[float]) -> float:
    """
    Regression beta from return series.
    Formula: β = Cov(stock, market) / Var(market)
    Use 5-year monthly returns vs benchmark index (S&P 500 / relevant market index).
    Minimum 60 observations required for statistical reliability.
    Source: Brealey, Myers & Allen — Principles of Corporate Finance, Ch.8.
    """
    import numpy as np
    if len(stock_returns) < 12:
        raise ValueError("Minimum 12 return observations required for beta estimation.")
    covariance = np.cov(stock_returns, market_returns)[0, 1]
    market_variance = np.var(market_returns, ddof=1)   # sample variance
    return covariance / market_variance if market_variance != 0 else 1.0

# CAPM cost of equity (for WACC Python validation)
def calculate_cost_of_equity(
    risk_free_rate: float, beta: float, market_premium: float
) -> float:
    """
    CAPM: Ke = Rf + β * (Rm - Rf)
    Source: Sharpe (1964), Lintner (1965).
    """
    return risk_free_rate + beta * market_premium

# Full WACC calculation (for Python-side validation before Excel build)
def calculate_wacc(
    risk_free_rate: float, beta: float, market_premium: float,
    cost_of_debt: float, debt_to_equity: float, tax_rate: float
) -> dict:
    """
    WACC = We*Ke + Wd*Kd*(1-t)
    Returns dict with all components for traceability.
    """
    ke = calculate_cost_of_equity(risk_free_rate, beta, market_premium)
    we = 1 / (1 + debt_to_equity)
    wd = debt_to_equity / (1 + debt_to_equity)
    wacc = we * ke + wd * cost_of_debt * (1 - tax_rate)
    return {
        "cost_of_equity": ke, "cost_of_debt_after_tax": cost_of_debt * (1 - tax_rate),
        "equity_weight": we, "debt_weight": wd, "wacc": wacc
    }
```

### TAB 12: RatioAnalysis
All ratios link to IncStmt + BalSheet. Zero hardcoded values.

```
LIQUIDITY RATIOS:
  Current Ratio       [=Current Assets / Current Liabilities]
  Quick Ratio         [=(Cash+AR) / Current Liabilities]
  Cash Ratio          [=Cash / Current Liabilities]

PROFITABILITY RATIOS:
  Gross Margin %      [=Gross Profit / Revenue]
  EBITDA Margin %     [=EBITDA / Revenue]
  EBIT Margin %       [=EBIT / Revenue]
  Net Margin %        [=Net Income / Revenue]
  Return on Assets    [=Net Income / Avg Total Assets]
  Return on Equity    [=Net Income / Avg Equity]
  Return on Capital   [=EBIT*(1-t) / (Debt+Equity)]

LEVERAGE RATIOS:
  Net Debt / EBITDA   [=(Total Debt-Cash)/EBITDA]
  Total Debt / EBITDA [=Total Debt/EBITDA]
  Interest Coverage   [=EBITDA/Interest Expense]
  Debt / Equity       [=Total Debt/Total Equity]
  Debt / Total Capital[=Total Debt/(Debt+Equity)]

EFFICIENCY RATIOS:
  Asset Turnover      [=Revenue/Avg Total Assets]
  DSO                 [=AR/(Revenue/365)]
  DPO                 [=AP/(COGS/365)]
  DIO                 [=Inventory/(COGS/365)]
  Cash Conversion Cycle [=DSO+DIO-DPO]

GROWTH RATES:
  Revenue Growth %    [=(Curr-Prior)/Prior]
  EBITDA Growth %     [=(Curr-Prior)/Prior]
  Net Income Growth % [=(Curr-Prior)/Prior]
  EPS Growth %        [=(Curr-Prior)/Prior]

COVENANT COMPLIANCE TRACKING (include when debt covenants are disclosed in filings):
  For each covenant, compare actual metric to threshold and flag status:
  
  | Covenant Metric      | Threshold (blue) | Actual (green link) | Status (formula)         |
  |----------------------|------------------|---------------------|--------------------------|
  | Net Debt / EBITDA ≤  | [blue — from CLA]| [=RatioAnalysis row]| =IF(Actual<=Threshold,"🟢 PASS","🔴 BREACH") |
  | Interest Coverage ≥  | [blue]           | [=RatioAnalysis row]| =IF(Actual>=Threshold,"🟢 PASS","🔴 BREACH") |
  | Min Liquidity ($mm)  | [blue]           | [=BalSheet cash]    | =IF(Actual>=Threshold,"🟢 PASS","🔴 BREACH") |
  | Debt/Total Cap ≤     | [blue]           | [=RatioAnalysis row]| =IF(Actual<=Threshold,"🟢 PASS","🔴 BREACH") |
  
  Add a headroom column: Headroom = ABS(Actual - Threshold) — shows buffer before breach.
  
  Covenant Hierarchy Validation (scenario check — must hold across all scenarios):
  - Leverage: Upside scenario < Base < Downside (lower leverage = stronger)
  - Coverage: Upside scenario > Base > Downside (higher coverage = stronger)
  - Liquidity: Upside scenario > Base > Downside (higher cash = stronger)
  
  Status summary cell on Dashboard:
  =IF(COUNTIF(covenant_range,"🔴 BREACH")>0,"⚠\u{fe0f} COVENANT BREACH RISK","✓ ALL COVENANTS PASSING")
```

### TAB 13: DCF (Discounted Cash Flow)

```
STEP 1: FREE CASH FLOW TO FIRM (FCFF)
  EBIT                            [green link → IncStmt]
  Tax Rate                        [green link → Assumptions]
  NOPAT                           [=EBIT*(1-TaxRate)]
  + D&A                           [green link → DepnSched]
  - CapEx                         [green link → DepnSched, negative]
  - Change in Net Working Capital [green link → WCSchedule, negative if increase]
  = FCFF (Unlevered Free Cash Flow)[=NOPAT+D&A-CapEx-ΔNWC]

STEP 2: TERMINAL VALUE
  Terminal Year FCFF              [=last proj year FCFF]
  Terminal Growth Rate (g)        [green link → Assumptions]
  WACC                            [green link → WACC tab]
  Terminal Value (Gordon Growth)  [=FCFF*(1+g)/(WACC-g)]
  PV of Terminal Value            [=TV/(1+WACC)^n]
  TV as % of Enterprise Value     [=PV_TV / EV — should be 60–80% for healthy biz]

STEP 3: DISCOUNT FACTORS
  Mid-year convention: discount at t-0.5 for each proj year
  Discount Factor                 [=1/(1+WACC)^(Year-0.5)]
  PV of each FCFF                 [=FCFF * Discount Factor]

STEP 4: ENTERPRISE VALUE
  Sum PV of FCFFs                 [=SUM(all PV FCFF)]
  + PV of Terminal Value          [=TV discounted]
  = Enterprise Value (EV)         [=PV FCFFs + PV TV]

STEP 5: EQUITY VALUE (BRIDGE)
  Enterprise Value                [=above]
  - Total Debt                    [green link → DebtSched total debt]
  + Cash & Equivalents            [green link → BalSheet cash]
  - Minority Interest             [blue input or zero]
  - Preferred Stock               [blue input or zero]
  = Equity Value                  [=EV - Debt + Cash - MI - Pref]
  ÷ Diluted Shares Outstanding    [blue input — from filings]
  = Implied Share Price           [=Equity Value / Shares]

STEP 6: IMPLIED MULTIPLES CHECK
  Implied EV/EBITDA               [=EV / LTM EBITDA — should align with comps]
  Implied P/E                     [=Share Price / EPS — sanity check]

STEP 7: TERMINAL VALUE — EXIT MULTIPLE METHOD (parallel to Gordon Growth)
  Final Year EBITDA               [green link → IncStmt last proj year]
  Exit Multiple (EV/EBITDA)       [blue input → Assumptions, Section F]
  Terminal Value (Exit Multiple)  [=Final EBITDA * Exit Multiple]
  PV of Terminal Value (EM)       [=TV_EM / (1+WACC)^n]
  EV (Exit Multiple Method)       [=PV FCFFs + PV TV_EM]
  Implied Share Price (EM)        [=( EV_EM - Debt + Cash ) / Shares]

  NOTE: Both terminal value methods are computed side-by-side.
  FootballField uses both as separate data points for triangulation.
  Typical sanity check: Gordon Growth EV and Exit Multiple EV should be within 15% of each other.
```

```python
# Helper — FCF CAGR (sourced from dcf_model.py pattern)
def calculate_fcf_cagr(fcf_series: list[float]) -> float:
    """
    Compound annual growth rate of the FCF series.
    Formula: CAGR = (FCF_last / FCF_first) ^ (1 / n_years) - 1
    Only valid when both endpoints are positive.
    """
    if len(fcf_series) < 2:
        return 0.0
    years = len(fcf_series) - 1
    if fcf_series[0] <= 0 or fcf_series[-1] <= 0:
        return 0.0  # CAGR undefined for negative/zero endpoints
    return (fcf_series[-1] / fcf_series[0]) ** (1 / years) - 1
```

### TAB 14: Sensitivity Analysis
Two-variable data tables + Tornado chart for driver ranking.

```
TABLE 1: Share Price vs WACC and Terminal Growth Rate
  Rows: WACC range (WACC-2% to WACC+2%, in 0.5% steps)
  Cols: Terminal growth rate (0.5% to 4.0%, in 0.5% steps)
  Cell formula: links to DCF implied share price
  Input rows/cols link to DCF assumption cells via data table

TABLE 2: Share Price vs Revenue Growth and EBITDA Margin
  Rows: Revenue growth (base-4% to base+4%)
  Cols: EBITDA margin (base-4% to base+4%)

TABLE 3: EV/EBITDA Exit Multiple vs WACC
  Alternative terminal value using exit multiple instead of Gordon Growth

TABLE 4: TORNADO CHART — Sensitivity Ranking by Driver Impact
  Variables tested (each ±10% from base):
    Revenue Growth Rate    [high/low EV delta]
    EBITDA Margin          [high/low EV delta]
    WACC                   [high/low EV delta]
    Terminal Growth Rate   [high/low EV delta]
    CapEx % of Revenue     [high/low EV delta]
    Exit Multiple (EM)     [high/low EV delta]
  Sorted descending by absolute range (widest bar at top)
  Chart: Horizontal bar chart, base case as center vertical line
  Color: Left bar = downside (red), right bar = upside (green)

FORMATTING:
  Green fill: >20% premium to current price
  Yellow fill: within ±10% of current price
  Red fill: >20% discount to current price
  (Use conditional formatting; never hardcoded colors)
```

```python
# Two-way sensitivity helper (sourced from dcf_model.py pattern)
def two_way_sensitivity(
    model,
    variable1: str, range1: list[float],
    variable2: str, range2: list[float]
) -> np.ndarray:
    """
    Pre-compute EV matrix for Excel data table population.
    variable options: 'wacc', 'terminal_growth', 'ebitda_margin', 'revenue_growth', 'exit_multiple'
    Formula: EV = PV(FCFFs) + PV(Terminal Value)
    Returns: 2D numpy array [len(range1) x len(range2)] of EV values.
    """
    import numpy as np
    results = np.zeros((len(range1), len(range2)))
    orig = {
        "wacc": model.wacc_components.get("wacc", 0.10),
        "terminal_growth": model.assumptions.get("terminal_growth", 0.03),
        "ebitda_margin": model.assumptions.get("ebitda_margin", [0.20] * 5),
        "revenue_growth": model.assumptions.get("revenue_growth", [0.10] * 5),
    }
    for i, v1 in enumerate(range1):
        for j, v2 in enumerate(range2):
            _apply(model, variable1, v1)
            _apply(model, variable2, v2)
            model.project_cash_flows()
            ev = model.calculate_enterprise_value()["enterprise_value"]
            results[i, j] = ev
    # Restore originals
    for k, v in orig.items():
        _apply(model, k, v)
    model.project_cash_flows()
    return results

def _apply(model, variable, value):
    n = model.assumptions.get("projection_years", 5)
    if variable == "wacc":
        model.wacc_components["wacc"] = value
    elif variable == "terminal_growth":
        model.assumptions["terminal_growth"] = value
    elif variable == "ebitda_margin":
        model.assumptions["ebitda_margin"] = [value] * n
    elif variable == "revenue_growth":
        model.assumptions["revenue_growth"] = [value] * n
```

### TAB 15: MonteCarlo (Monte Carlo Simulation)
Run 1,000–10,000 iterations sampling probability distributions for key inputs.
Output: probability distribution of EV, confidence intervals, VaR, probability of hitting target.

```
SECTION A: SIMULATION SETUP
  Number of Iterations             [blue input — default 5,000; range 1,000–10,000]
  Random Seed (for reproducibility)[blue input — default 42]

SECTION B: INPUT DISTRIBUTIONS
  Variable              | Distribution | Parameters
  Revenue Growth (Y1)   | Normal       | Mean = base, σ = 2%
  EBITDA Margin         | Normal       | Mean = base, σ = 1.5%
  Terminal Growth Rate  | Triangular   | Min=1%, Mode=base, Max=4%
  WACC                  | Normal       | Mean = base, σ = 0.5%
  Exit Multiple (EM)    | Uniform      | Min = base-2x, Max = base+2x
  [All distribution parameters: blue inputs linked to Assumptions]

SECTION C: RESULTS TABLE (populated by Python script)
  Statistic              | Value
  Mean EV                | [formula from simulation output]
  Median EV (P50)        | [formula]
  Std Deviation          | [formula]
  P5 (5th percentile)    | [formula — extreme downside]
  P25 (25th percentile)  | [formula — bear case]
  P75 (75th percentile)  | [formula — bull case]
  P95 (95th percentile)  | [formula — extreme upside]
  Prob(EV > Target)      | [formula — probability of exceeding user-set target]
  Value at Risk (VaR 5%) | [formula — P5 EV as downside risk measure]

SECTION D: CHARTS
  Chart 1: Histogram — EV distribution (50 bins), with P5/P50/P95 vertical lines
  Chart 2: Cumulative probability curve (S-curve) — EV on X-axis, probability on Y-axis
  Chart 3: Sensitivity contribution — bar chart showing which variable drives most variance
```

```python
import numpy as np

def run_monte_carlo(
    base_assumptions: dict,
    distributions: dict,
    n_iterations: int = 5000,
    seed: int = 42
) -> dict:
    """
    Monte Carlo simulation for DCF valuation.
    
    base_assumptions: dict with keys matching DCFModel.set_assumptions() args
    distributions: dict mapping variable -> {'type': 'normal'|'triangular'|'uniform', 'params': {...}}
    
    Returns dict with: ev_distribution, statistics, confidence_intervals, var_5pct
    
    Statistical validation:
      - n >= 1,000 for stable mean/std; n >= 5,000 for stable percentiles
      - Check convergence: run at n=1,000 and n=5,000; if mean differs >2%, increase n
    """
    rng = np.random.default_rng(seed)
    ev_results = np.zeros(n_iterations)

    for i in range(n_iterations):
        sampled = {}
        for var, spec in distributions.items():
            dist = spec["type"]
            p    = spec["params"]
            if dist == "normal":
                sampled[var] = rng.normal(p["mean"], p["std"])
            elif dist == "triangular":
                sampled[var] = rng.triangular(p["min"], p["mode"], p["max"])
            elif dist == "uniform":
                sampled[var] = rng.uniform(p["min"], p["max"])

        # Merge sampled values into assumptions and compute EV
        assumptions = {**base_assumptions, **sampled}
        ev = _compute_ev(assumptions)   # calls project_cash_flows + calculate_enterprise_value
        ev_results[i] = ev

    percentiles = np.percentile(ev_results, [5, 10, 25, 50, 75, 90, 95])
    return {
        "ev_distribution": ev_results,
        "mean": float(np.mean(ev_results)),
        "median": float(percentiles[3]),
        "std_dev": float(np.std(ev_results)),
        "p5": float(percentiles[0]),
        "p25": float(percentiles[2]),
        "p75": float(percentiles[4]),
        "p95": float(percentiles[6]),
        "var_5pct": float(percentiles[0]),   # Value at Risk at 5% confidence level
    }

def probability_of_exceeding(ev_distribution: np.ndarray, target_ev: float) -> float:
    """Probability that simulated EV exceeds a user-defined target. Formula: count(EV>target)/n"""
    return float(np.mean(ev_distribution > target_ev))
```

### TAB 16: ScenarioPlan (Scenario Planning with Probability Weights)
Structured best/base/worst case framework with probability-weighted expected value.

```
SECTION A: SCENARIO DEFINITIONS
  Scenario    | Probability | Revenue CAGR | EBITDA Margin | WACC  | Terminal g
  Bear Case   | [blue %]    | [blue]       | [blue]        | [blue]| [blue]
  Base Case   | [blue %]    | [blue]       | [blue]        | [blue]| [blue]
  Bull Case   | [blue %]    | [blue]       | [blue]        | [blue]| [blue]
  Check: probabilities must sum to 100% → validation cell

SECTION B: SCENARIO OUTPUTS (auto-calculated, all green links)
  Scenario    | EV          | Equity Value | Share Price   | EV/EBITDA
  Bear Case   | [formula]   | [formula]    | [formula]     | [formula]
  Base Case   | [formula]   | [formula]    | [formula]     | [formula]
  Bull Case   | [formula]   | [formula]    | [formula]     | [formula]
  Expected    | [=SUMPRODUCT(probs, EVs)]                  | [probability-weighted]

SECTION C: KEY METRICS BY SCENARIO
  Metric              | Bear  | Base  | Bull  | Expected
  Revenue (Y5)        |       |       |       | [=SUMPRODUCT]
  EBITDA (Y5)         |       |       |       |
  Net Debt/EBITDA     |       |       |       |
  FCF Yield           |       |       |       |

SECTION C2: CREDIT METRIC HIERARCHY VALIDATION
  After computing all three scenarios, validate that the hierarchy holds correctly.
  If any check fails, assumptions are internally inconsistent — fix before delivery.

  Absolute metrics (higher is better for Bull):
  =IF(Bull_NI > Base_NI AND Base_NI > Bear_NI, "✓ NI hierarchy", "✗ CHECK NI")
  =IF(Bull_EBITDA > Base_EBITDA AND Base_EBITDA > Bear_EBITDA, "✓ EBITDA hierarchy", "✗ CHECK")
  =IF(Bull_FCF > Base_FCF AND Base_FCF > Bear_FCF, "✓ FCF hierarchy", "✗ CHECK")

  Margin metrics (higher is better for Bull):
  =IF(Bull_GM > Base_GM AND Base_GM > Bear_GM, "✓ GM% hierarchy", "✗ CHECK")
  =IF(Bull_EBITDA_Margin > Base_EBITDA_Margin AND Base_EBITDA_Margin > Bear_EBITDA_Margin, "✓ EBITDA margin", "✗")
  =IF(Bull_NI_Margin > Base_NI_Margin, "✓ NI% hierarchy", "✗ CHECK")

  Credit / leverage metrics (INVERTED — lower leverage is better for Bull):
  =IF(Bull_NetDebt_EBITDA < Base_NetDebt_EBITDA AND Base_NetDebt_EBITDA < Bear_NetDebt_EBITDA, "✓ Leverage", "✗")
  =IF(Bull_InterestCoverage > Base_InterestCoverage AND Base_InterestCoverage > Bear_InterestCoverage, "✓ Coverage", "✗")

  Master check: =IF(COUNTIF(hierarchy_checks,"✗*")=0,"✓ ALL HIERARCHIES PASS","✗ FIX SCENARIOS")

SECTION D: DECISION TREE VISUALIZATION
  Branch probabilities shown as percentage labels on chart
  Node outcomes: EV per scenario + probability-weighted EV at terminal node
  Chart: Tree diagram built from native Excel shapes or bar chart approximation

FORMATTING:
  Bear row: light red fill
  Base row: light blue fill
  Bull row: light green fill
  Expected row: yellow fill (key output)
```

### TAB 17: FootballField (Football Field Chart)
Bar chart showing valuation range from all methods including Monte Carlo P5–P95 band.

```
TABLE OF RANGES:
  Method                  | Low    | High   | Source Sheet
  52-Week Trading Range   | blue   | blue   | Market data
  Analyst Price Targets   | blue   | blue   | From docs/research
  EV/EBITDA Comps         | formula| formula| CompsAnalysis
  P/E Comps               | formula| formula| CompsAnalysis
  DCF — Gordon Growth     | formula| formula| Sensitivity min/max
  DCF — Exit Multiple     | formula| formula| Sensitivity min/max
  Monte Carlo P5–P95      | formula| formula| MonteCarlo tab
  Monte Carlo P50 (base)  | formula| formula| MonteCarlo tab
  Scenario Bear–Bull Range| formula| formula| ScenarioPlan tab

Current Price marker: blue input line across all bars

CHART: Horizontal bar chart (bar from Low to High per method)
- X-axis: Price range
- Y-axis: Valuation method labels
- Color: Consistent palette per method; Monte Carlo bar uses gradient fill
- Current price shown as vertical dashed line overlay
```

### TAB 18: CompsAnalysis (Comparable Company Analysis)

```
COMPS TABLE:
  Columns: Company | Revenue | EBITDA | Net Income | EV | Market Cap |
           EV/Rev | EV/EBITDA | P/E | EV/EBIT | Price | 52W High | 52W Low |
           LTM Revenue Growth | LTM EBITDA Margin

  Rows: Each comparable company (minimum 5 comps)

  All comp data: blue (sourced from filings/market data — tagged with source)

STATISTICS ROW:
  Mean    [=AVERAGE()]
  Median  [=MEDIAN()]
  25th pct[=QUARTILE(,1)]
  75th pct[=QUARTILE(,3)]
  Min     [=MIN()]
  Max     [=MAX()]

IMPLIED VALUATION FOR TARGET:
  Using Mean multiple:
    EV (EV/EBITDA)    [=Mean_EV_EBITDA * Subject_EBITDA]
    EV (EV/Revenue)   [=Mean_EV_Rev * Subject_Revenue]
    Equity Value      [=EV - Debt + Cash]
    Implied Price     [=Equity Value / Shares]
  
  Using Median multiple: [same structure]
  
  RANGE:
    Low  [=MIN(implied prices)]
    High [=MAX(implied prices)]
    These feed directly → FootballField tab
```

---

## Phase 4 — Excel Build Rules (zero-error requirements)

### Setup
```python
from openpyxl import Workbook
from openpyxl.styles import (
    Font, PatternFill, Alignment, Border, Side,
    numbers as xl_numbers
)
from openpyxl.utils import get_column_letter

TAB_ORDER = [
    "Cover", "Dashboard", "Assumptions", "Historicals",
    "IncStmt", "BalSheet", "CashFlow", "DebtSched",
    "DepnSched", "WCSchedule", "WACC", "RatioAnalysis",
    "DCF", "Sensitivity", "FootballField", "CompsAnalysis"
]

wb = Workbook()
# Create all sheets in correct order, rename first sheet
for i, name in enumerate(TAB_ORDER):
    if i == 0:
        ws = wb.active
        ws.title = name
    else:
        ws = wb.create_sheet(name)
```

### Header row styling (consistent across ALL tabs)
```python
def style_header(ws, row, col, text, bg="1F4E79", fg="FFFFFF"):
    cell = ws.cell(row=row, column=col, value=text)
    cell.font = Font(name="Calibri", size=10, bold=True, color=fg)
    cell.fill = PatternFill("solid", fgColor=bg)
    cell.alignment = Alignment(horizontal="center", vertical="center")
    return cell

def section_header(ws, row, col, text):
    """Light blue section headers within a schedule"""
    cell = ws.cell(row=row, column=col, value=text)
    cell.font = Font(name="Calibri", size=10, bold=True, color="FFFFFF")
    cell.fill = PatternFill("solid", fgColor="2E75B6")
    return cell
```

### Standard tab structure (EVERY tab)
```python
def setup_tab_header(ws, title, unit_note="All figures in USD millions unless stated"):
    # Row 1: Tab title
    ws['A1'] = title
    ws['A1'].font = Font(name="Calibri", size=14, bold=True, color="1F4E79")
    # Row 2: Units
    ws['A2'] = unit_note
    ws['A2'].font = Font(name="Calibri", size=9, color="666666", italic=True)
    # Row 3: blank spacer
    # Row 4: Column headers start here
```

### Freeze panes (per CFI p.33)
```python
# Freeze rows 1-4 (header) and column A (labels) on every schedule tab
ws.freeze_panes = "B5"
```

### Column width standards
```python
ws.column_dimensions['A'].width = 32   # Row labels
ws.column_dimensions['B'].width = 10   # Units column
# Year columns C onwards: width 13
for col in range(3, 15):
    ws.column_dimensions[get_column_letter(col)].width = 13
```

### Cross-sheet reference pattern
```python
# Every formula linking another sheet must use exact tab name
# Example: IncStmt pulling revenue growth from Assumptions
ws_incstmt['D10'] = "='Assumptions'!D8"

# CashFlow pulling net income from IncStmt
ws_cashflow['C8'] = "='IncStmt'!C45"

# BalSheet pulling net PP&E from DepnSched
ws_balsheet['C22'] = "='DepnSched'!C55"
```

### Safe division (mandatory for all ratio/margin formulas)
```python
# ALWAYS wrap divisions in IFERROR or IF guard
ws['D15'] = '=IFERROR(C15/C8,"-")'         # Gross margin
ws['E20'] = '=IF(C20=0,"-",C19/C20)'       # EBITDA margin
ws['F30'] = '=IFERROR((C30-B30)/B30,"-")'  # YoY growth
```

---

## Phase 5 — Validation & Quality Checks

### Run after every build
```bash
python scripts/recalc.py financial_model.xlsx 60
```
Fix ALL errors before delivery. Common issues:
- `#REF!` → broken cross-sheet link; check tab name spelling exactly
- `#DIV/0!` → add IF/IFERROR guard
- `#VALUE!` → non-numeric input; check blue cells
- `#NAME?` → formula typo; check function names

### Manual verification checklist
- [ ] Balance Sheet balances every year (Total Assets = Total L+E)
- [ ] Cash Flow ending cash = Balance Sheet cash every year
- [ ] Total D&A from DepnSched = D&A on IncStmt and CashFlow
- [ ] Total Interest from DebtSched = Interest on IncStmt
- [ ] AR, AP, Inventory on BalSheet = WCSchedule outputs
- [ ] LT Debt on BalSheet = DebtSched closing balance
- [ ] WACC tab WACC value feeds DCF tab
- [ ] DCF implied price feeds FootballField
- [ ] Comps implied ranges feed FootballField
- [ ] All blue cells have source comments
- [ ] No year displays as "2,024" — use text format `@`
- [ ] All zeros display as "-"
- [ ] All negatives in brackets — no minus signs
- [ ] Color coding applied: blue inputs, black formulas, green cross-sheet links
- [ ] Freeze panes on all schedule tabs (B5)
- [ ] Tab names match cross-sheet formula references exactly

---

## Phase 6 — Delivery

1. Save to `/mnt/user-data/outputs/<CompanyName>-Financial-Model.xlsx`
2. Run `python scripts/recalc.py` — confirm zero errors
3. Call `present_files`
4. Summarize in 3–4 sentences: company modeled, years covered, key DCF output, implied valuation range from football field
5. Offer to: adjust assumptions, add scenarios (bull/base/bear), add a segment model, or update with new data

---

## Error Handling

| Problem | Fix |
|---------|-----|
| Missing historical data | Use what's available; mark gaps as "N/A"; flag in Cover checks |
| Inconsistent numbers across docs | Use most recent filing; note discrepancy in source comment |
| Circular reference (revolver/interest) | Enable iterative calculation in Excel settings; document in Cover |
| Balance sheet won't balance | Check WC → BalSheet links; check retained earnings corkscrew |
| #REF! after sheet rename | Check all cross-sheet formulas use new exact tab name |
| Negative terminal value | WACC < growth rate — warn user, suggest adjusting inputs |
| recalc.py timeout | Increase timeout to 120s; split model into sub-files if needed |

Never stop mid-task. Deliver the most complete model possible and clearly note any gaps.

---

## Phase 7 — Dashboard Tab (Full Specification)

The Dashboard is the FIRST thing executives see after the Cover. It must show all critical outputs
in one place with no calculations — only green links and charts. Per CFI p.21–28: outputs first.

### Layout (row-by-row)
```
Row  1:  Company Name (large, bold, merged A1:K1)
Row  2:  "Financial Model Dashboard | All figures in USD millions"
Row  3:  Projection scenario active: [link → Assumptions!ScenarioSwitch]
Row  4:  blank

Row  5–9: KPI METRIC CARDS (one per column, 5 cards)
  Card 1: Revenue (LTM)          [green link → IncStmt last hist year]
  Card 2: EBITDA Margin %        [green link → IncStmt]
  Card 3: Net Debt / EBITDA      [green link → RatioAnalysis]
  Card 4: DCF Implied Price      [green link → DCF implied share price]
  Card 5: Football Field Range   [green link → FootballField low–high]

  Card styling:
    Top cell: metric label (bold, small, grey text)
    Middle cell: value (large, bold, colored by performance vs prior year)
    Bottom cell: vs prior year delta (▲ green / ▼ red using conditional format)

Row 11: blank separator

Row 12–28: INCOME STATEMENT SUMMARY TABLE
  Columns: Last 3 hist years + 5 proj years
  Rows: Revenue | Gross Profit | EBITDA | EBIT | Net Income + key margins
  All green links from IncStmt

Row 30: blank

Row 31–36: KEY RATIOS SNAPSHOT (2-column layout)
  Left: Leverage (Net Debt/EBITDA, Interest Coverage, Debt/Equity)
  Right: Returns (ROE, ROIC, Asset Turnover)
  All green links from RatioAnalysis

Row 38: blank

Row 39–55: CHARTS (embedded — see Phase 9 for chart specs)
  Chart 1: Revenue & EBITDA bar chart (hist + proj)
  Chart 2: Margin trend lines (Gross / EBITDA / Net)
  Chart 3: FCF bridge (CFO - CapEx)
  Chart 4: Debt schedule waterfall (opening → additions → repayments → closing)
```

### KPI card Python implementation
```python
def add_kpi_card(ws, start_col, label, value_formula, delta_formula, accent_color="2E75B6"):
    # Label row
    label_cell = ws.cell(row=5, column=start_col, value=label)
    label_cell.font = Font(name="Calibri", size=9, bold=True, color="666666")

    # Value row (large)
    val_cell = ws.cell(row=6, column=start_col, value=value_formula)
    val_cell.font = Font(name="Calibri", size=20, bold=True, color=accent_color)
    val_cell.alignment = Alignment(horizontal="center")

    # Delta row (▲/▼ with conditional formatting applied separately)
    delta_cell = ws.cell(row=7, column=start_col, value=delta_formula)
    delta_cell.font = Font(name="Calibri", size=10)
    delta_cell.alignment = Alignment(horizontal="center")

    # Card border (thin box around rows 5–7 for this column)
    thin = Side(style="thin", color="DDDDDD")
    for r in range(5, 8):
        c = ws.cell(row=r, column=start_col)
        c.border = Border(left=thin, right=thin,
                          top=thin if r==5 else Side(style=None),
                          bottom=thin if r==7 else Side(style=None))
```

---

## Phase 8 — Historicals Tab (Full Specification)

The Historicals tab is the RAW DATA ENTRY point. Every historical number comes from here.
All other tabs pull from Historicals for historical periods — never re-enter numbers.

### Structure
```
SECTION A: INCOME STATEMENT HISTORICALS
  Row labels in col A | Units in col B | Years in cols C, D, E... (3–5 years)
  
  Revenue                  [BLUE — source-tagged from filings]
  COGS                     [BLUE]
  Gross Profit             [formula = Revenue - COGS — verify against filing]
  SG&A                     [BLUE]
  R&D (if applicable)      [BLUE]
  Other OpEx               [BLUE]
  EBITDA                   [formula = Gross Profit - SG&A - R&D - Other]
  D&A                      [BLUE — from cash flow or footnotes]
  EBIT                     [formula = EBITDA - D&A]
  Interest Expense         [BLUE]
  Other Non-Op Income      [BLUE]
  EBT                      [formula = EBIT - Interest + Other]
  Income Tax               [BLUE]
  Net Income               [formula = EBT - Tax]
  
  CHECK: Net Income matches filing?  [=IF(ABS(C_formula-C_filing)<0.1,"✓","✗ CHECK")]

SECTION B: BALANCE SHEET HISTORICALS
  ASSETS:
  Cash                     [BLUE]
  Accounts Receivable      [BLUE]
  Inventory                [BLUE]
  Other Current Assets     [BLUE]
  PP&E (Gross)             [BLUE]
  Accumulated Depreciation [BLUE]
  PP&E (Net)               [formula = Gross - Accum Depr]
  Goodwill                 [BLUE]
  Other LT Assets          [BLUE]
  Total Assets             [formula = SUM — verify vs filing]
  
  LIABILITIES:
  Accounts Payable         [BLUE]
  Accrued Expenses         [BLUE]
  Current Debt             [BLUE]
  Long-Term Debt           [BLUE]
  Other LT Liabilities     [BLUE]
  Total Liabilities        [formula = SUM]
  
  EQUITY:
  Common Stock             [BLUE]
  Retained Earnings        [BLUE]
  Other Equity             [BLUE]
  Total Equity             [formula = SUM]
  
  CHECK: Assets = Liabilities + Equity?  [=IF(ABS(Assets-(Liab+Equity))<0.1,"✓","✗")]

SECTION C: CASH FLOW HISTORICALS
  CFO                      [BLUE — from filing]
  CFI                      [BLUE]
  CFF                      [BLUE]
  CapEx                    [BLUE — from CFI section or footnotes]
  D&A (from CF)            [BLUE — crosscheck vs IS D&A]
  Free Cash Flow           [formula = CFO - CapEx]
  
  CHECK: Ending Cash = Beginning + CFO + CFI + CFF?  [formula check]

SECTION D: PER-SHARE DATA
  Diluted Shares (mm)      [BLUE]
  EPS (Diluted)            [BLUE from filing; check vs formula = NI/Shares]
  DPS (Dividends Per Share)[BLUE]
  Book Value Per Share     [formula = Total Equity / Shares]

SECTION E: SOURCE DOCUMENTATION
  Table: Year | Line Item | Value Used | Source Document | Page | URL
  One row per blue input — full audit trail
```

### Key rule: Historicals is the ONE and ONLY place historical numbers live
```python
# IncStmt historical columns ALWAYS link back to Historicals:
ws_incstmt['C8'] = "='Historicals'!C5"   # Revenue FY2022
ws_incstmt['D8'] = "='Historicals'!D5"   # Revenue FY2023
ws_incstmt['E8'] = "='Historicals'!E5"   # Revenue FY2024

# NEVER enter the same number twice in the model
# If a number appears on 3 sheets, it must trace back to one blue cell on Historicals
```

---

## Phase 9 — Charts Specification

All charts embedded as native Excel charts (not PNG images) for dynamic updating.

### Chart 1: Revenue & EBITDA Bar Chart (Dashboard)
```python
from openpyxl.chart import BarChart, Reference, Series

def add_revenue_ebitda_chart(ws_dashboard, ws_incstmt):
    chart = BarChart()
    chart.type = "col"
    chart.grouping = "clustered"
    chart.title = "Revenue & EBITDA ($mm)"
    chart.y_axis.title = "USD Millions"
    chart.style = 10
    chart.width = 18
    chart.height = 12

    # Revenue series — links to IncStmt rows (adjust row numbers to actual build)
    rev_data = Reference(ws_incstmt, min_col=3, max_col=10, min_row=8, max_row=8)
    ebitda_data = Reference(ws_incstmt, min_col=3, max_col=10, min_row=20, max_row=20)
    years = Reference(ws_incstmt, min_col=3, max_col=10, min_row=1, max_row=1)

    rev_series = Series(rev_data, title="Revenue")
    rev_series.graphicalProperties.solidFill = "2E75B6"

    ebitda_series = Series(ebitda_data, title="EBITDA")
    ebitda_series.graphicalProperties.solidFill = "ED7D31"

    chart.series.append(rev_series)
    chart.series.append(ebitda_series)
    chart.set_categories(years)

    # Anchor to Dashboard cell
    ws_dashboard.add_chart(chart, "A39")
```

### Chart 2: Margin Trend Lines (Dashboard)
```python
from openpyxl.chart import LineChart

def add_margin_chart(ws_dashboard, ws_incstmt):
    chart = LineChart()
    chart.title = "Margin Trends (%)"
    chart.y_axis.title = "Margin %"
    chart.y_axis.numFmt = "0.0%"
    chart.style = 10
    chart.width = 18
    chart.height = 12

    # Gross margin, EBITDA margin, Net margin rows
    for row, label, color in [
        (22, "Gross Margin", "2E75B6"),
        (23, "EBITDA Margin", "ED7D31"),
        (24, "Net Margin", "A9D18E"),
    ]:
        data = Reference(ws_incstmt, min_col=3, max_col=10, min_row=row, max_row=row)
        series = Series(data, title=label)
        series.graphicalProperties.line.solidFill = color
        series.graphicalProperties.line.width = 20000  # 2pt
        chart.series.append(series)

    ws_dashboard.add_chart(chart, "J39")
```

### Chart 3: Football Field (FootballField tab)
```python
from openpyxl.chart import BarChart, Reference, Series

def add_football_field_chart(ws_ff):
    """Horizontal floating bar chart — each method shows a range"""
    chart = BarChart()
    chart.type = "bar"       # horizontal bars
    chart.grouping = "stacked"
    chart.title = "Football Field Valuation Analysis"
    chart.x_axis.title = "Implied Share Price ($)"
    chart.style = 10
    chart.width = 22
    chart.height = 14

    # Invisible base series (from zero to Low value — same fill as background)
    base = Reference(ws_ff, min_col=2, max_col=2, min_row=2, max_row=8)
    base_series = Series(base, title="Base")
    base_series.graphicalProperties.solidFill = "FFFFFF"
    base_series.graphicalProperties.line.solidFill = "FFFFFF"

    # Visible range series (High - Low)
    rng = Reference(ws_ff, min_col=3, max_col=3, min_row=2, max_row=8)
    rng_series = Series(rng, title="Range")
    rng_series.graphicalProperties.solidFill = "2E75B6"

    chart.series.append(base_series)
    chart.series.append(rng_series)

    # Method labels on Y axis
    cats = Reference(ws_ff, min_col=1, max_col=1, min_row=2, max_row=8)
    chart.set_categories(cats)

    chart.legend = None
    ws_ff.add_chart(chart, "E2")
```

---

## Phase 10 — Scenario Engine (Bull / Base / Bear)

Every model must support three scenarios. Scenario switch on Assumptions tab controls all projections.

### Assumptions tab scenario structure
```python
# Row 2 of Assumptions: Scenario selector
ws_assumptions['B2'] = "Scenario:"
ws_assumptions['C2'] = 2    # 1=Bear, 2=Base, 3=Bull  — BLUE input

# For every driver, define three values side by side:
# Col D = Bear | Col E = Base | Col F = Bull | Col G = Active (formula picks scenario)

# Example: Revenue Growth FY1
ws_assumptions['A10'] = "Revenue Growth — FY1"
ws_assumptions['D10'] = 0.03   # Bear: 3%      — BLUE
ws_assumptions['E10'] = 0.07   # Base: 7%      — BLUE
ws_assumptions['F10'] = 0.12   # Bull: 12%     — BLUE
ws_assumptions['G10'] = '=CHOOSE($C$2,D10,E10,F10)'   # Active — BLACK formula

# All other sheets reference col G (the active scenario value):
ws_incstmt['D8'] = "=IncStmt!C8*(1+'Assumptions'!G10)"
```

### Scenario summary table (on Assumptions tab)
```
                    Bear    Base    Bull    Active
Revenue Growth FY1  3.0%    7.0%   12.0%   [=CHOOSE]
EBITDA Margin       20.0%  24.0%   28.0%   [=CHOOSE]
Terminal Growth      1.5%   2.5%    3.5%   [=CHOOSE]
WACC               12.0%  10.5%    9.0%   [=CHOOSE]
Implied DCF Price  $XX.XX $XX.XX  $XX.XX  [=from DCF]
```

### Scenario indicator (visible on every tab)
```python
def add_scenario_banner(ws):
    """Add a small scenario status cell in top-right corner of every tab"""
    # Find last column in use + 2
    ws['L1'] = "=IF('Assumptions'!$C$2=1,\"⚠ BEAR\",IF('Assumptions'!$C$2=2,\"✓ BASE\",\"▲ BULL\"))"
    ws['L1'].font = Font(name="Calibri", size=9, bold=True)
    # Conditional formatting: red for Bear, green for Base, blue for Bull
    from openpyxl.formatting.rule import CellIsRule
    from openpyxl.styles import PatternFill
    ws.conditional_formatting.add('L1', CellIsRule(
        operator='equal', formula=['"⚠ BEAR"'],
        fill=PatternFill("solid", fgColor="FFE0E0")
    ))
```

---

## Phase 11 — Model Checks System

All checks must be visible on Cover tab AND repeated as a small indicator on each sheet.

### Master checks table (Cover tab)
```
CHECK                              STATUS      NOTE
Balance Sheet Balanced?            ✓ / ✗       =IF(BalSheet check passes,"✓ Balanced","✗ ERROR")
Cash Flow Ties to Balance Sheet?   ✓ / ✗       =IF(CashFlow check passes,"✓","✗")
D&A Consistent (IS vs CF)?         ✓ / ✗       =IF(ABS(IS_DA - CF_DA)<0.1,"✓","✗")
Interest Consistent (IS vs Debt)?  ✓ / ✗       =IF(ABS(IS_Int - DS_Int)<0.1,"✓","✗")
Revolver Within Limit?             ✓ / ✗       =IF(DebtSched revolver check,"✓","✗")
Debt Schedule Ties to Balance?     ✓ / ✗       =IF(ABS(DS_total - BS_debt)<0.1,"✓","✗")
AR/Inv/AP Tie to Balance Sheet?    ✓ / ✗       =IF(WC checks pass,"✓","✗")
DCF WACC > Terminal Growth?        ✓ / ✗       =IF(WACC>g,"✓","✗ NEGATIVE TV RISK")
TV as % of EV (<85% is healthy)    XX.X%       =PV_TV/EV
Net Income Sign Consistent?        ✓ / ✗       =IF(SIGN(NI)=SIGN(EBT*(1-t)),"✓","✗")
All Checks Passing?                ✓ / ✗       =IF(COUNTIF(checks,"✗")=0,"✓ ALL CLEAR","✗ "&COUNTIF(checks,"✗")&" ERRORS")
```

### Python check implementation
```python
def add_model_checks(ws_cover, row_start=20):
    checks = [
        ("Balance Sheet Balanced?",
         "=IF(ABS('BalSheet'!B50)<0.1,\"✓ Balanced\",\"✗ CHECK\")"),
        ("Cash Flow Ties to Balance Sheet?",
         "=IF(ABS('CashFlow'!C_end-'BalSheet'!C_cash)<0.1,\"✓\",\"✗\")"),
        ("D&A Consistent (IncStmt vs CashFlow)?",
         "=IF(ABS('IncStmt'!C_da-'CashFlow'!C_da)<0.1,\"✓\",\"✗\")"),
        ("Interest Consistent (IncStmt vs DebtSched)?",
         "=IF(ABS('IncStmt'!C_int-'DebtSched'!C_int)<0.1,\"✓\",\"✗\")"),
        ("Revolver Within Limit?",
         "='DebtSched'!revolver_check_cell"),
        ("DCF WACC > Terminal Growth Rate?",
         "=IF('WACC'!wacc_cell>'Assumptions'!tgr_cell,\"✓\",\"✗ NEGATIVE TV RISK\")"),
    ]
    for i, (label, formula) in enumerate(checks):
        r = row_start + i
        ws_cover.cell(row=r, column=1, value=label).font = Font(name="Calibri", size=10)
        status_cell = ws_cover.cell(row=r, column=2, value=formula)
        status_cell.font = Font(name="Calibri", size=10, bold=True)
        # Conditional format: green if "✓", red if "✗"
        from openpyxl.formatting.rule import ContainsText
        from openpyxl.formatting.rule import CellIsRule
```

---

## Phase 12 — Complete Formula Cross-Reference Map

Every cross-sheet dependency documented. Build in this exact order to avoid broken references.

### Build sequence (MUST follow this order)
```
Step  1: Create all 16 worksheets (empty)
Step  2: Build Historicals — enter all blue inputs with source comments
Step  3: Build Assumptions — enter all blue drivers and projection inputs
Step  4: Build IncStmt — historical cols link to Historicals; proj cols formula-driven
Step  5: Build DepnSched — links CapEx% from Assumptions; D&A feeds IncStmt + CashFlow
Step  6: Build WCSchedule — links Revenue/COGS from IncStmt; DSO/DPO/DIO from Assumptions
Step  7: Build DebtSched — links rates/maturities from Assumptions; Interest feeds IncStmt
Step  8: Build BalSheet — links AR/Inv/AP from WCSchedule; PP&E from DepnSched;
                           Debt from DebtSched; Cash from CashFlow (circular — build last)
Step  9: Build CashFlow — links NI from IncStmt; D&A from DepnSched;
                           WC changes from WCSchedule; CapEx from DepnSched;
                           debt movements from DebtSched
Step 10: Resolve circularity — CashFlow ending cash → BalSheet cash → no further deps
Step 11: Build WACC — links TaxRate/D-E from Assumptions; Kd from DebtSched
Step 12: Build RatioAnalysis — all green links from IncStmt + BalSheet
Step 13: Build DCF — links FCFF components; WACC from WACC tab
Step 14: Build Sensitivity — data tables referencing DCF implied price
Step 15: Build CompsAnalysis — blue comps data + implied valuation formulas
Step 16: Build FootballField — links DCF range from Sensitivity; Comps range from CompsAnalysis
Step 17: Build Dashboard — all green links; add charts last
Step 18: Build Cover — model checks link to check formulas on each tab
Step 19: Run recalc.py — fix ALL errors
Step 20: Final validation checklist
```

### Critical cross-sheet formula reference table
```
FROM Sheet    | FROM Cell  | TO Sheet     | Purpose
-------------|------------|--------------|----------------------------------
Historicals  | Rev cols   | IncStmt      | Historical revenue (hist years)
Assumptions  | GrowthRate | IncStmt      | Revenue projection driver
Assumptions  | COGS%      | IncStmt      | COGS projection
Assumptions  | DSO/DPO    | WCSchedule   | Working capital days drivers
Assumptions  | CapEx%     | DepnSched    | Capital expenditure projection
Assumptions  | DebtRates  | DebtSched    | Interest rate inputs
Assumptions  | TaxRate    | IncStmt      | Tax projection
Assumptions  | TaxRate    | WACC         | After-tax cost of debt
Assumptions  | TaxRate    | DCF          | NOPAT calculation
Assumptions  | ERP, Rf    | WACC         | CAPM inputs
Assumptions  | TGR        | DCF          | Terminal growth rate
IncStmt      | Revenue    | WCSchedule   | AR/Inventory calculation base
IncStmt      | COGS       | WCSchedule   | AP/Inventory calculation base
IncStmt      | NI         | CashFlow     | Starting point (indirect method)
IncStmt      | NI         | BalSheet     | Retained earnings corkscrew
DepnSched    | Total D&A  | IncStmt      | Depreciation expense
DepnSched    | Total D&A  | CashFlow     | Add-back in CFO
DepnSched    | Net PP&E   | BalSheet     | Non-current asset
DepnSched    | CapEx      | CashFlow     | Investing outflow
WCSchedule   | AR         | BalSheet     | Current asset
WCSchedule   | Inventory  | BalSheet     | Current asset
WCSchedule   | AP         | BalSheet     | Current liability
WCSchedule   | ΔWC        | CashFlow     | Working capital change in CFO
DebtSched    | Interest   | IncStmt      | Interest expense
DebtSched    | LT Debt    | BalSheet     | Non-current liability
DebtSched    | Curr Debt  | BalSheet     | Current liability
DebtSched    | Borrowings | CashFlow     | Financing inflow
DebtSched    | Repayments | CashFlow     | Financing outflow
CashFlow     | End Cash   | BalSheet     | Cash & equivalents
WACC         | WACC value | DCF          | Discount rate
WACC         | WACC value | Assumptions  | Green link display
DCF          | ImpliedPx  | FootballField| DCF range (via Sensitivity)
DCF          | ImpliedPx  | Dashboard    | KPI card
Sensitivity  | Low/High   | FootballField| DCF scenario range
CompsAnalysis| Low/High   | FootballField| Comps implied range
RatioAnalysis| All ratios | Dashboard    | KPI snapshot section
```

---

## Phase 13 — Number Format Application (Complete Reference)

Apply formats consistently using openpyxl after setting cell values.

```python
from openpyxl.styles.numbers import FORMAT_GENERAL

# Format constants — apply to cell.number_format
FMT = {
    # Financial values
    "usd":        '#,##0;(#,##0);"-"',
    "usd1":       '#,##0.0;(#,##0.0);"-"',
    "usd_mm":     '#,##0.0;(#,##0.0);"-"',    # millions, 1dp
    # Rates and margins
    "pct0":       '0%;(0%);"-"',
    "pct1":       '0.0%;(0.0%);"-"',
    "pct2":       '0.00%;(0.00%);"-"',
    # Multiples
    "mult1":      '0.0x;(0.0x);"-"',
    "mult2":      '0.00x;(0.00x);"-"',
    # Days / turns
    "days":       '#,##0.0;(#,##0.0);"-"',
    # Year labels — ALWAYS text, never numeric (prevents "2,024")
    "year":       '@',
    # Per share
    "pershare":   '$#,##0.00;($#,##0.00);"-"',
    # Basis points
    "bps":        '#,##0" bps";(#,##0" bps");"-"',
}

def apply_fmt(ws, cell_ref, fmt_key):
    ws[cell_ref].number_format = FMT[fmt_key]

# Example: apply to entire column range
def fmt_column(ws, col, start_row, end_row, fmt_key):
    for row in range(start_row, end_row + 1):
        ws.cell(row=row, column=col).number_format = FMT[fmt_key]

# Income Statement formatting rules:
# Revenue rows → "usd_mm"
# Margin rows  → "pct1"
# Growth rows  → "pct1"
# EPS rows     → "pershare"
# Year headers → "year"
```

---

## Phase 14 — Advanced Build Checks (Run Before Delivery)

### Structural integrity script
```python
def run_structural_checks(wb):
    """Run all model integrity checks and return a report"""
    issues = []

    # Check 1: All required sheets present
    required = ['Cover','Dashboard','Assumptions','Historicals','IncStmt','BalSheet',
                'CashFlow','DebtSched','DepnSched','WCSchedule','WACC',
                'RatioAnalysis','DCF','Sensitivity','FootballField','CompsAnalysis']
    missing = [s for s in required if s not in wb.sheetnames]
    if missing:
        issues.append(f"MISSING SHEETS: {missing}")

    # Check 2: Year headers are text (not numeric — would show as 2,024)
    for sheet_name in ['IncStmt','BalSheet','CashFlow']:
        ws = wb[sheet_name]
        for col in range(3, 12):
            cell = ws.cell(row=4, column=col)
            if isinstance(cell.value, (int, float)) and 2000 < cell.value < 2050:
                issues.append(f"{sheet_name}!{cell.coordinate}: Year is numeric, use text string")

    # Check 3: No hardcoded zeros where formulas expected
    for sheet_name in ['BalSheet', 'CashFlow']:
        ws = wb[sheet_name]
        for row in ws.iter_rows():
            for cell in row:
                if cell.value == 0 and cell.font and cell.font.color:
                    color = cell.font.color.rgb if cell.font.color.rgb else ""
                    if color == "FF000000":  # Black = should be formula, not hardcode
                        issues.append(f"{sheet_name}!{cell.coordinate}: Zero in black (formula) cell")

    # Check 4: Blue cells have comments (source documentation)
    blue_no_comment = []
    for sheet_name in ['Historicals', 'Assumptions']:
        ws = wb[sheet_name]
        for row in ws.iter_rows():
            for cell in row:
                if cell.font and cell.font.color:
                    try:
                        rgb = cell.font.color.rgb
                        if rgb == "FF0000FF" and cell.comment is None:  # Blue, no comment
                            blue_no_comment.append(f"{sheet_name}!{cell.coordinate}")
                    except: pass
    if blue_no_comment[:5]:
        issues.append(f"Blue cells without source comment: {blue_no_comment[:5]} (first 5)")

    return issues

# Run before delivery:
issues = run_structural_checks(wb)
if issues:
    for issue in issues:
        print(f"  ISSUE: {issue}")
else:
    print("  All structural checks passed")
```

### Final pre-delivery checklist (extended)
```
FORMULAS:
- [ ] recalc.py returns status: "success", total_errors: 0
- [ ] No hardcoded numbers in black (formula) cells on any schedule tab
- [ ] All historical numbers trace back to single entry on Historicals tab
- [ ] All drivers trace back to Assumptions tab (no duplicate inputs)

LINKING:
- [ ] IncStmt hist years → Historicals (green)
- [ ] IncStmt proj years → formula using Assumptions drivers (black)
- [ ] BalSheet all proj cells → supporting schedules (green)
- [ ] CashFlow → IncStmt + DepnSched + WCSchedule + DebtSched (green)
- [ ] DCF FCFF components → IncStmt + DepnSched + WCSchedule (green)
- [ ] WACC → Assumptions (green)
- [ ] Football Field → DCF Sensitivity + CompsAnalysis (green)

BALANCE CHECKS:
- [ ] Balance sheet balances all 8+ years
- [ ] Ending cash = BS cash all 8+ years
- [ ] D&A matches IS and CF all years
- [ ] Interest matches IS and DebtSched all years
- [ ] Debt balances match IS, CF and BS all years

FORMATTING:
- [ ] All year headers are text strings (not numbers)
- [ ] All zeros show as "-"
- [ ] All negatives in brackets
- [ ] Blue = input, Black = formula, Green = cross-sheet link
- [ ] Units stated on every tab ("All figures in USD millions")
- [ ] Global units marker top-left of every schedule tab
- [ ] Freeze panes at B5 on all schedule tabs
- [ ] Column A width 32 (labels), B width 10 (units), C+ width 13 (years)

SCENARIOS:
- [ ] Scenario switch works (1→Bear, 2→Base, 3→Bull)
- [ ] All three scenarios produce different DCF implied prices
- [ ] Scenario indicator visible on every tab
- [ ] Football field shows scenario range

CHARTS:
- [ ] Revenue & EBITDA chart renders correctly on Dashboard
- [ ] Margin trend chart renders correctly on Dashboard
- [ ] Football field chart shows all methods with current price marker
- [ ] Charts update when assumptions change
```

---

## Phase 15 — One-Pager Company Profile (Full Specification)

The One-Pager is a standalone summary sheet — the FIRST tab executives print and distribute.
Per CFI p.87–94: it must contain all critical facts about the company on exactly one page.

### Layout (designed for single A4/Letter printout)
```
┌─────────────────────────────────────────────────────────────┐
│  COMPANY NAME           [Logo placeholder]   [Date]         │
│  Sector | Industry | Exchange: TICKER        [Current Price]│
├──────────────────┬──────────────────────────────────────────┤
│ COMPANY OVERVIEW │ KEY FINANCIALS SUMMARY                   │
│                  │                                          │
│ Founded:         │         FY2022   FY2023   FY2024  FY2025E│
│ HQ:              │ Revenue                                  │
│ Employees:       │ EBITDA                                   │
│ Website:         │ Net Income                               │
│ CEO:             │ EPS (Diluted)                            │
│ CFO:             │ FCF                                      │
│                  │                                          │
│ BUSINESS DESC    │ MARGINS                                  │
│ 3–4 line summary │ Gross Margin %                           │
│ of what the co.  │ EBITDA Margin %                          │
│ does             │ Net Margin %                             │
├──────────────────┴──────────────────────────────────────────┤
│ CAPITAL STRUCTURE         │ VALUATION METRICS               │
│ Share Price:              │ EV/EBITDA (LTM):                │
│ Shares Outstanding (mm):  │ EV/EBITDA (NTM):                │
│ Market Cap ($mm):         │ P/E (LTM):                      │
│ (+) Total Debt:           │ P/E (NTM):                      │
│ (–) Cash:                 │ EV/Revenue (LTM):               │
│ = Enterprise Value ($mm): │ Dividend Yield:                 │
│ Net Debt / EBITDA:        │ DCF Implied Price:              │
│ Interest Coverage:        │ Football Field Range:           │
├────────────────────────────────────────────────────────────┤
│ CREDIT PROFILE            │ KEY RISKS                       │
│ S&P Rating:               │ 1. [risk from docs]            │
│ Moody's Rating:           │ 2. [risk from docs]            │
│ Debt Maturity Profile:    │ 3. [risk from docs]            │
│ Revolver Availability:    │                                │
├────────────────────────────────────────────────────────────┤
│ SOURCES: Annual Report FY2024 | 10-K | Earnings Call Q4   │
└────────────────────────────────────────────────────────────┘
```

### One-Pager Python implementation
```python
def build_one_pager(ws, wb):
    """Build One-Pager as first visible tab — all values green-linked to model"""
    ws.title = "OnePager"

    # Print setup — MUST fit on exactly one page
    from openpyxl.worksheet.page import PageMargins, PrintPageSetup
    ws.page_setup.orientation = ws.ORIENTATION_LANDSCAPE
    ws.page_setup.paperSize = ws.PAPERSIZE_A4
    ws.page_setup.fitToPage = True
    ws.page_setup.fitToWidth = 1
    ws.page_setup.fitToHeight = 1
    ws.page_margins = PageMargins(left=0.4, right=0.4, top=0.4, bottom=0.4)

    # Tab color — dark navy for cover/profile tabs (CFI convention)
    ws.sheet_properties.tabColor = "1F4E79"

    # Header: Company name + ticker (blue — entered by user)
    ws['A1'] = "COMPANY NAME"
    ws['A1'].font = Font(name="Calibri", size=18, bold=True, color="1F4E79")

    ws['A2'] = "Sector | Industry | Exchange: TICKER"
    ws['A2'].font = Font(name="Calibri", size=10, color="666666")

    # All financial values: green links to model sheets
    # Capital structure block
    ws['A20'] = "Share Price ($)"
    ws['B20'] = "='Assumptions'!share_price_cell"   # green link
    ws['B20'].font = Font(name="Calibri", size=10, color="008000")

    ws['A21'] = "Shares Outstanding (mm)"
    ws['B21'] = "='Assumptions'!shares_cell"
    ws['B21'].font = Font(name="Calibri", size=10, color="008000")

    ws['A22'] = "Market Cap ($mm)"
    ws['B22'] = "='OnePager'!B20*'OnePager'!B21"   # local formula
    ws['B22'].font = Font(name="Calibri", size=10, color="000000")

    ws['A23'] = "(+) Total Debt ($mm)"
    ws['B23'] = "='DebtSched'!total_debt_cell"
    ws['B23'].font = Font(name="Calibri", size=10, color="008000")

    ws['A24'] = "(–) Cash & Equivalents ($mm)"
    ws['B24'] = "='BalSheet'!cash_latest_cell"
    ws['B24'].font = Font(name="Calibri", size=10, color="008000")

    ws['A25'] = "Enterprise Value ($mm)"
    ws['B25'] = "=B22+B23-B24"   # black formula
    ws['B25'].font = Font(name="Calibri", size=10, bold=True, color="000000")

    # Valuation metrics
    ws['D20'] = "EV/EBITDA (LTM)"
    ws['E20'] = "=IFERROR('OnePager'!B25/'IncStmt'!ltm_ebitda_cell,\"-\")"
    ws['E20'].font = Font(name="Calibri", size=10, color="000000")

    ws['D21'] = "DCF Implied Price"
    ws['E21'] = "='DCF'!implied_price_cell"
    ws['E21'].font = Font(name="Calibri", size=10, color="008000")

    ws['D22'] = "Football Field Low"
    ws['E22'] = "='FootballField'!ff_low_cell"
    ws['E22'].font = Font(name="Calibri", size=10, color="008000")

    ws['D23'] = "Football Field High"
    ws['E23'] = "='FootballField'!ff_high_cell"
    ws['E23'].font = Font(name="Calibri", size=10, color="008000")
```

### One-Pager tab color convention (apply to ALL tabs)
```python
# Tab color scheme — industry convention per CFI
TAB_COLORS = {
    "OnePager":     "1F4E79",   # Dark navy   — cover/profile
    "Cover":        "1F4E79",   # Dark navy   — cover
    "Dashboard":    "2E75B6",   # Blue        — outputs
    "Assumptions":  "ED7D31",   # Orange      — inputs/drivers
    "Historicals":  "ED7D31",   # Orange      — inputs
    "IncStmt":      "70AD47",   # Green       — 3-statement
    "BalSheet":     "70AD47",   # Green       — 3-statement
    "CashFlow":     "70AD47",   # Green       — 3-statement
    "DebtSched":    "FFC000",   # Amber       — supporting schedules
    "DepnSched":    "FFC000",   # Amber       — supporting schedules
    "WCSchedule":   "FFC000",   # Amber       — supporting schedules
    "WACC":         "7030A0",   # Purple      — valuation inputs
    "RatioAnalysis":"4472C4",   # Mid-blue    — analysis
    "DCF":          "C00000",   # Red         — valuation output
    "Sensitivity":  "C00000",   # Red         — valuation output
    "FootballField":"C00000",   # Red         — valuation output
    "CompsAnalysis":"C00000",   # Red         — valuation output
}

def apply_tab_colors(wb):
    for sheet_name, color in TAB_COLORS.items():
        if sheet_name in wb.sheetnames:
            wb[sheet_name].sheet_properties.tabColor = color
```

---

## Phase 16 — Three-Statement Model Integration (Full Linkage Spec)

The 3-statement model (IncStmt + BalSheet + CashFlow) must be FULLY INTEGRATED.
Every number that appears on more than one statement must be formula-linked — never re-entered.
Per CFI p.78: "Only putting links in the financial statements makes them easier to connect."

### The 14 critical linkage points
```
LINK 01: Net Income → Retained Earnings (BalSheet)
  BalSheet Retained Earnings (proj) = Prior RE + IncStmt Net Income - Dividends
  Formula: ='BalSheet'!RE_prior + 'IncStmt'!NI_curr - 'Assumptions'!dividends

LINK 02: Net Income → Cash Flow Statement (top of CFO)
  CashFlow Net Income = IncStmt Net Income
  Formula: ='IncStmt'!NI_curr

LINK 03: D&A → Income Statement AND Cash Flow
  IncStmt D&A = DepnSched Total D&A       (green link)
  CashFlow D&A add-back = same cell        (green link — NEVER re-link from IncStmt)

LINK 04: CapEx → Cash Flow Investing AND PP&E rollforward
  CashFlow CapEx = DepnSched CapEx row     (green link, shown negative)
  DepnSched PP&E opening + CapEx - Depr = Net PP&E → BalSheet

LINK 05: Ending Cash → Balance Sheet
  BalSheet Cash = CashFlow Ending Cash     (green link — resolves circularity)
  CashFlow Beginning Cash = Prior BalSheet Cash (green link — corkscrew)

LINK 06: Accounts Receivable → Balance Sheet AND Cash Flow
  BalSheet AR = WCSchedule AR closing      (green link)
  CashFlow ΔAR = -(WCSchedule AR curr - AR prior)  (green link)

LINK 07: Inventory → Balance Sheet AND Cash Flow
  BalSheet Inventory = WCSchedule Inv closing  (green link)
  CashFlow ΔInv = -(WCSchedule Inv curr - Inv prior)

LINK 08: Accounts Payable → Balance Sheet AND Cash Flow
  BalSheet AP = WCSchedule AP closing      (green link)
  CashFlow ΔAP = WCSchedule AP curr - AP prior

LINK 09: Interest Expense → Income Statement AND Debt Schedule
  IncStmt Interest = DebtSched Total Interest    (green link)
  Only ONE source: always pull from DebtSched

LINK 10: Long-Term Debt → Balance Sheet AND Debt Schedule
  BalSheet LT Debt = DebtSched LT Debt closing balance  (green link)
  BalSheet Current Debt = DebtSched current maturities  (green link)

LINK 11: New Borrowings + Repayments → Cash Flow Financing
  CashFlow Debt Raised = DebtSched total new borrowings  (green link)
  CashFlow Debt Repaid = DebtSched total repayments      (green link, negative)

LINK 12: Net PP&E → Balance Sheet AND Depreciation Schedule
  BalSheet Net PP&E = DepnSched PP&E net closing  (green link)

LINK 13: Tax → Income Statement formula consistency
  IncStmt Tax = IF(EBT > 0, EBT * TaxRate, 0)  — never negative tax on losses
  EffectiveTax = IFERROR(Tax / EBT, "-")

LINK 14: WACC → DCF Discount Rate
  DCF WACC = WACC!wacc_output_cell  (green link — single source)
  DCF Bear/Bull WACC = WACC +/- sensitivity step  (blue inputs on Sensitivity tab)

LINK 15: SBC → Cash Flow AND Retained Earnings (add when SBC is disclosed)
  CashFlow SBC add-back = IncStmt SBC line      (green link, positive — non-cash)
  BalSheet RE corkscrew: Prior RE + NI + SBC - Dividends = Ending RE
  Check: =IF(ABS(Prior_RE + NI + SBC - Dividends - Ending_RE)<0.01,"✓","✗ RE ERROR")
  NOTE: SBC increases equity (APIC) and is a non-cash charge on the IS.
  Never omit SBC from the RE roll-forward if it appears in the IS.

LINK 16: Equity Issuance → Balance Sheet AND Cash Flow Financing (add when company raises equity)
  ΔCommon Stock / APIC on BalSheet = Equity Issuance in CFF  (must net to zero)
  Equity Financing Tie-Out:
  =IF(ABS(ΔCommonStock_APIC_BS - EquityIssuance_CFF)<0.01,"✓","✗ EQUITY TIE-OUT")
  
  Year 0 Equity Tie-Out (for startup / formation year models):
  =IF(ABS(EquityRaised_Year0 - BeginningEquityCapital_Year1)<0.01,"✓","✗ YEAR 0 EQUITY")
  Interpretation: money raised at founding must equal the opening equity on BS Year 1.

LINK 17: Monthly vs Annual Cash Tie-Out (add when model includes monthly granularity)
  If the model runs both a monthly and an annual view:
  Closing Cash (Monthly, Dec) = Closing Cash (Annual)  must equal zero difference
  =IF(ABS(ClosingCash_Monthly_Dec - ClosingCash_Annual)<0.01,"✓","✗ MONTHLY/ANNUAL MISMATCH")
```

### Circularity management (revolver + interest)
Per CFI p.67–68: the revolver creates a circular reference (cash → revolver → interest → NI → cash).

```python
# In the Excel workbook properties — MUST enable iterative calculation
# Set via openpyxl workbook calculation properties:
from openpyxl.workbook.defined_name import DefinedName
wb.calculation.iterateCount = 100
wb.calculation.iterateDelta = 0.001

# Document clearly on Cover tab:
cover_circ_note = (
    "NOTE: This model contains a circular reference between the Revolver "
    "and Interest Expense. Excel iterative calculation is enabled "
    "(100 iterations, delta 0.001). Do NOT disable circular references "
    "or the revolver will not solve correctly."
)
```

### 3-Statement sanity check formulas (add to every year column)

Full set of checks — all must show ✓ before delivery:

| Check | Formula | Expected |
|-------|---------|----------|
| Balance Sheet Balance | Assets - Liabilities - Equity | = 0 |
| Cash Tie-Out | CF Ending Cash - BS Cash | = 0 |
| Net Income Link | IS Net Income - CF Starting Net Income | = 0 |
| Retained Earnings | Prior RE + NI + SBC - Dividends - Ending RE | = 0 |
| Equity Financing | ΔCommon Stock/APIC (BS) - Equity Issuance (CFF) | = 0 |
| Year 0 Equity | Equity Raised Year 0 - Beginning Equity Year 1 | = 0 |
| Monthly/Annual Cash | CF Closing Cash (Monthly Dec) - CF Closing Cash (Annual) | = 0 |
| NOL DTA Tie | NOLSchedule DTA - BalSheet DTA | = 0 |
| RE Hierarchy | Bull NI > Base NI > Bear NI | TRUE |
| Leverage Hierarchy | Bull NetDebt/EBITDA < Base < Bear | TRUE |

```python
# At the bottom of CashFlow tab — these must all show ✓ every year
def add_3stmt_checks(ws_cf, ws_bs, ws_is, year_col):
    c = year_col

    # Check 1: BS balances
    formula_bs = f"=IF(ABS('BalSheet'!{c}50)<0.1,\"✓\",\"✗ BS\")"

    # Check 2: Ending cash matches
    formula_cash = f"=IF(ABS('CashFlow'!{c}_end-'BalSheet'!{c}_cash)<0.1,\"✓\",\"✗ Cash\")"

    # Check 3: NI consistent IS vs CF
    formula_ni = f"=IF(ABS('IncStmt'!{c}_ni-'CashFlow'!{c}_ni)<0.1,\"✓\",\"✗ NI\")"

    # Check 4: D&A consistent IS vs CF vs DepnSched
    formula_da = (
        f"=IF(AND(ABS('IncStmt'!{c}_da-'DepnSched'!{c}_da)<0.1,"
        f"ABS('CashFlow'!{c}_da-'DepnSched'!{c}_da)<0.1),\"✓\",\"✗ D&A\")"
    )

    # Check 5: Interest consistent IS vs DebtSched
    formula_int = f"=IF(ABS('IncStmt'!{c}_int-'DebtSched'!{c}_int)<0.1,\"✓\",\"✗ Int\")"
```

---

## Phase 17 — Comparable & Precedent Transaction Analysis

The CompsAnalysis tab covers two distinct analyses per CFI best practice:
**Trading Comps** (public market) and **Precedent Transactions** (M&A deal multiples).

### Section A: Trading Comps (Public Company Comparables)
Already specified in Phase 3. Key additions:

```
PREMIUM/(DISCOUNT) TO MEAN MULTIPLE:
  Subject EV/EBITDA             [=DCF EV / Subject LTM EBITDA]
  Mean Comp EV/EBITDA           [=MEDIAN of comps]
  Premium / (Discount)          [=IFERROR((Subject-Mean)/Mean,"-")]

LTM vs NTM MULTIPLES:
  Always show both LTM (Last Twelve Months) and NTM (Next Twelve Months)
  LTM EBITDA = last 4 quarters from filings  [blue — sourced]
  NTM EBITDA = consensus estimate or model   [blue — sourced OR green from IncStmt proj]
```

### Section B: Precedent Transactions
```
TRANSACTION COMPS TABLE:
  Columns: Target | Acquirer | Date | Deal Value ($mm) | EV ($mm) |
           LTM Revenue | LTM EBITDA | EV/Revenue | EV/EBITDA |
           Control Premium % | Strategic/Financial | Source

  Rows: Each precedent deal (minimum 5 transactions, ideally 8–10)
  Data: ALL BLUE — sourced from deal announcements, SEC filings, press releases
  Source tag on every row: company + filing + date

STATISTICS:
  Mean / Median / 25th–75th percentile — same as trading comps

IMPLIED VALUATION FOR TARGET (from transactions):
  EV (EV/EBITDA transaction mean)  [=Trans_Mean * Subject_EBITDA]
  EV (EV/EBITDA transaction median)[=Trans_Median * Subject_EBITDA]
  Equity Value                      [=EV - Debt + Cash]
  Implied Price                     [=Equity Value / Shares]

  Range (Low / High)                → feeds FootballField tab

SEARCH GUIDANCE:
  Use web_search to verify deal multiples:
  - Search: "[company name] acquisition [year] EV/EBITDA multiple"
  - Cross-check: Bloomberg, Capital IQ, press releases, 8-K filings
  - Tag source year — transaction multiples from >5 years ago less relevant
```

### Transaction vs Trading comps — key differences to document in model
```
                   Trading Comps          Precedent Transactions
Multiple basis     Minority stake (mkt)   Control premium included
Timing             Current market         Point-in-time (historical)
Premium            None                   15–30% control premium typical
Relevance          Current sentiment      M&A deal context
When to use        Primary valuation      Sanity check / M&A context
Football Field     Yes — own bar          Yes — separate bar
```

---

## Phase 18 — Sensitivity Heatmap Formatting

The Sensitivity tab data tables must be formatted as color-coded heatmaps
so the user can instantly see which scenario combinations are attractive.

### Conditional formatting rules for sensitivity tables
```python
from openpyxl.formatting.rule import ColorScaleRule, CellIsRule
from openpyxl.styles import PatternFill

def apply_sensitivity_heatmap(ws, data_range, current_price):
    """
    Apply 3-color scale: Red (low) → Yellow (at price) → Green (above)
    data_range: e.g. "C5:H12"
    current_price: float, current trading price
    """
    # 3-color scale: red → yellow → green
    color_scale = ColorScaleRule(
        start_type="min", start_color="C00000",    # deep red — low value
        mid_type="num", mid_value=current_price,
        mid_color="FFFF00",                         # yellow — at current price
        end_type="max", end_color="70AD47"          # green — premium to price
    )
    ws.conditional_formatting.add(data_range, color_scale)

    # Bold the cell closest to DCF base case (mark the intersection)
    # This is the cell where Row=Base WACC, Col=Base TGR
    # Identify by formula — mark with thick border
    from openpyxl.styles import Border, Side
    thick = Side(style="medium", color="1F4E79")
    base_cell = ws['E8']   # adjust to actual base case cell
    base_cell.border = Border(
        left=thick, right=thick, top=thick, bottom=thick
    )

def add_sensitivity_labels(ws):
    """Add clear axis labels to sensitivity tables"""
    # Table 1 header
    ws['B3'] = "Share Price vs WACC & Terminal Growth Rate"
    ws['B3'].font = Font(name="Calibri", size=11, bold=True, color="1F4E79")

    ws['B4'] = "← WACC (rows) vs Terminal Growth Rate (cols) →"
    ws['B4'].font = Font(name="Calibri", size=9, italic=True, color="666666")

    # Axis labels
    ws['A5'] = "WACC →"   # row axis label
    ws['C4'] = "TGR →"    # col axis label

    # Premium/(discount) to current price — add below each table
    # Formula: =(sensitivity_value - current_price) / current_price
```

### Sensitivity table data table setup (openpyxl)
```python
# NOTE: Excel data tables (TABLE feature) must be set via VBA or manually.
# In openpyxl, build sensitivity values using Python loops that replicate
# what Excel data tables would compute — pre-calculate all combinations.

def build_sensitivity_matrix(base_price_formula, wacc_values, tgr_values):
    """
    Pre-compute sensitivity matrix.
    In the actual Excel file, reference cells link back to DCF;
    Python pre-fills initial values, Excel data table recalculates on open.
    
    wacc_values: list of WACC assumptions e.g. [0.08, 0.085, 0.09, 0.095, 0.10, 0.105]
    tgr_values:  list of TGR assumptions  e.g. [0.015, 0.02, 0.025, 0.03, 0.035]
    """
    matrix = []
    for wacc in wacc_values:
        row = []
        for tgr in tgr_values:
            # Gordon Growth terminal value formula
            # TV = FCFF_terminal * (1+g) / (WACC - g)
            # Sensitivity: vary WACC and TGR, keep FCFF constant at base
            # This is a placeholder; actual model uses Excel row/column input cells
            row.append(f"=DCF!implied_price_cell")   # data table fills this
        matrix.append(row)
    return matrix
```

---

## Phase 19 — Print Setup & Page Breaks

Per CFI p.87: print setup is critical for client-ready model delivery.
Every tab must be print-ready before delivery.

```python
def setup_print_area(ws, last_col_letter, last_row):
    """Configure professional print settings for every schedule tab"""
    from openpyxl.worksheet.page import PageMargins

    # Print area
    ws.print_area = f"A1:{last_col_letter}{last_row}"

    # Page setup — landscape for wide schedules, portrait for Cover/OnePager
    ws.page_setup.orientation = ws.ORIENTATION_LANDSCAPE
    ws.page_setup.paperSize = ws.PAPERSIZE_LETTER
    ws.page_setup.fitToPage = True
    ws.page_setup.fitToWidth = 1       # fit all columns on one page width
    ws.page_setup.fitToHeight = 0      # allow multiple pages tall

    # Margins (0.5 inch all sides — tight but readable)
    ws.page_margins = PageMargins(
        left=0.5, right=0.5, top=0.75, bottom=0.75,
        header=0.3, footer=0.3
    )

    # Repeat header rows on every printed page (rows 1–4)
    ws.print_title_rows = "1:4"

    # Repeat row labels column on every printed page
    ws.print_title_cols = "A:B"

    # Header: company name left, tab name center, date right
    ws.oddHeader.left.text  = "&\"Calibri,Bold\"&10[Company Name]"
    ws.oddHeader.center.text = "&\"Calibri\"&10" + ws.title
    ws.oddHeader.right.text  = "&\"Calibri\"&10&D"

    # Footer: page number center, file name right
    ws.oddFooter.center.text = "&\"Calibri\"&9Page &P of &N"
    ws.oddFooter.right.text  = "&\"Calibri\"&9&F"

def add_page_breaks(ws, break_rows):
    """Add manual page breaks at natural section boundaries"""
    from openpyxl.worksheet.pagebreak import Break
    for row_num in break_rows:
        ws.row_breaks.append(Break(id=row_num))

# Apply to every tab in the model
def setup_all_tabs_print(wb):
    schedule_tabs = [
        "OnePager", "Cover", "Dashboard", "Assumptions", "Historicals",
        "IncStmt", "BalSheet", "CashFlow", "DebtSched", "DepnSched",
        "WCSchedule", "WACC", "RatioAnalysis", "DCF",
        "Sensitivity", "MonteCarlo", "ScenarioPlan", "FootballField", "CompsAnalysis"
    ]
    for tab in schedule_tabs:
        if tab in wb.sheetnames:
            ws = wb[tab]
            # Estimate last row/col (adjust per actual content)
            setup_print_area(ws, "M", 80)
```

---

## Phase 20 — Pro Forma Adjustments

When documents contain one-time items, acquisitions, or non-recurring charges,
pro forma (adjusted) figures must be calculated alongside reported figures.

### Pro forma income statement adjustments
```
REPORTED vs ADJUSTED (PRO FORMA):

Revenue:
  Reported Revenue                [blue — from filing]
  (+) Acquired Revenue (prorated) [blue — from deal docs, if M&A]
  (-) Divested Revenue            [blue — from disposal docs]
  = Pro Forma Revenue             [formula]

EBITDA:
  Reported EBITDA                 [formula = Gross - OpEx]
  (+) Non-recurring charges       [blue — restructuring, legal, one-time items]
  (+) Stock-based compensation    [blue — added back for cash EBITDA]
  (+) M&A transaction costs       [blue]
  (-) Non-recurring gains         [blue — asset sales, insurance proceeds]
  = Adjusted EBITDA               [formula = sum of above]
  = Adjusted EBITDA Margin %      [formula = Adj EBITDA / Pro Forma Revenue]

Net Income:
  Reported Net Income             [formula from IncStmt]
  (+) After-tax non-recurring items [formula = pre-tax adj * (1-TaxRate)]
  = Adjusted Net Income           [formula]
  = Adjusted EPS                  [formula = Adj NI / Diluted Shares]
```

### Where pro forma adjustments live
```python
# Pro forma adjustments go on a dedicated sub-section of Historicals tab
# Clearly labeled: "REPORTED" section above, "PRO FORMA ADJUSTMENTS" section below,
# "ADJUSTED (PRO FORMA)" section at bottom

# All adjustment cells: BLUE (inputs sourced from filings/press releases)
# All adjusted totals: BLACK formula (= Reported + Adjustments)
# CompsAnalysis and DCF use ADJUSTED figures for multiples and FCFF
# Always show both reported and adjusted — never suppress reported figures

# Source comment on every adjustment cell:
# "Source: Q4 2024 Earnings Release, 'Adjusted EBITDA reconciliation table, p.8'"
```

---

## Phase 21 — Partial Inputs Warning (Per CFI p.84)

CFI explicitly warns: partial inputs are the most dangerous and hardest-to-find error in models.

### What is a partial input
A partial input is a formula cell where someone has manually added a hardcoded number:
```
WRONG:  =C8*1.07 + 45     ← the "+45" is a partial input — invisible, breaks model
CORRECT: =C8*1.07          ← pure formula, traceable
```

### How to detect and prevent partial inputs
```python
def scan_for_partial_inputs(wb):
    """
    Scan all formula cells for embedded numeric constants.
    A partial input is a formula (starts with =) that contains
    a raw number not from a cell reference.
    """
    import re
    partial_inputs = []

    for sheet in wb.sheetnames:
        ws = wb[sheet]
        for row in ws.iter_rows():
            for cell in row:
                if cell.value and isinstance(cell.value, str) and cell.value.startswith("="):
                    formula = cell.value
                    # Remove cell references and function names to isolate raw numbers
                    cleaned = re.sub(r"[A-Z]+\d+", "", formula)      # remove cell refs
                    cleaned = re.sub(r"'[^']+'![A-Z]+\d+", "", cleaned)  # remove cross-sheet refs
                    cleaned = re.sub(r"[A-Z]+\(", "", cleaned)         # remove functions
                    # Find remaining raw numbers
                    raw_nums = re.findall(r"\b\d+\.?\d*\b", cleaned)
                    # Filter out common safe constants (0, 1, 100, 365, 12, 2)
                    safe = {"0", "1", "100", "365", "12", "2", "0.5"}
                    bad = [n for n in raw_nums if n not in safe]
                    if bad:
                        partial_inputs.append({
                            "sheet": sheet,
                            "cell": cell.coordinate,
                            "formula": formula,
                            "embedded_values": bad
                        })

    return partial_inputs

# Run before delivery — must return empty list
partials = scan_for_partial_inputs(wb)
if partials:
    print(f"WARNING: {len(partials)} partial inputs found:")
    for p in partials[:10]:
        print(f"  {p['sheet']}!{p['cell']}: {p['embedded_values']}")
```

---

## Phase 23 — Model Type Variant Extensions

When the user requests a model type beyond standard corporate DCF, append these tab extensions
after Tab 19 (OnePager). All standard 19 tabs remain unchanged.

### Project Finance Extension (infrastructure, real estate, energy)
```
Tab 20: ProjectCF      — Project cash flow model (revenue, opex, maintenance capex)
Tab 21: DSCRSchedule   — Debt service coverage ratio schedule per debt tranche
Tab 22: LiquidityRsvr  — Reserve accounts (DSRA, MMRA) corkscrew

Key metrics:
  DSCR = CFADS / Debt Service    [must remain above covenant threshold, typically 1.20x]
  LLCR (Loan Life Coverage Ratio): =NPV(FCFFs) / Outstanding Debt
  PLCR (Project Life Coverage Ratio): similar to LLCR over full project life

Assumptions extension (Section G):
  Concession/lease term, construction period, ramp-up schedule
  Power price / toll revenue / rent escalation
  O&M cost escalation rate
  Reserve account required levels
```

### M&A / Acquisition Extension
```
Tab 20: SynergyModel   — Revenue + cost synergies phased over 3 years
Tab 21: AccDilution    — Accretion/dilution analysis (EPS impact)
Tab 22: PurchasePxAlloc— Purchase price allocation (goodwill, intangibles)

Key metrics:
  Accretion/Dilution % = (Pro Forma EPS - Standalone EPS) / Standalone EPS
  Goodwill = Purchase Price - Fair Value of Net Assets
  Synergy NPV = NPV of after-tax synergies discounted at WACC
  Break-even Synergies = minimum synergies for deal to be EPS neutral

Assumptions extension (Section H):
  Purchase price and form of consideration (cash / stock / mix)
  Synergy phasing schedule (Year 1: 25%, Year 2: 75%, Year 3: 100%)
  Integration cost estimates (one-time charge)
  Target D&A step-up (from fair value uplift)
```

### LBO Extension
```
Tab 20: LBOReturns     — Returns analysis (IRR, MOIC) at entry/exit
Tab 21: DebtCapacity   — Debt capacity assessment (EBITDA coverage, FCF sweep)
Tab 22: ManagementRoll — Management rollover equity and option pool

Key metrics:
  IRR: solve for r where NPV(equity cash flows) = 0
  MOIC (Money-on-Invested-Capital) = Exit Equity / Entry Equity
  Cash-on-Cash: same as MOIC for equity investors
  Debt / EBITDA at entry: typically 4.0x–6.0x for sponsor deals

Assumptions extension (Section I):
  Entry EV/EBITDA multiple, leverage at entry (Sr. Secured, Sub, Mezz)
  PIK vs cash interest split per tranche
  Exit multiple and hold period (3/5/7 years)
  Management equity %, option pool %
  Dividend recapitalization assumptions (if applicable)

LBO returns sensitivity:
  2D table: Entry multiple (rows) vs Exit multiple (cols) → IRR grid
  2D table: Entry leverage (rows) vs Exit multiple (cols) → MOIC grid
```

---

## Phase 24 — Quick Debug Workflow

When the master check shows errors (✗), use this structured workflow to isolate and fix:

```
STEP 1: Identify failing check category
  → Scroll to the checks section at the bottom of CashFlow tab
  → Note which check(s) show ✗ (BS / Cash / NI / RE / Equity / NOL / Hierarchy)

STEP 2: Navigate to source of error by category

  ✗ BS (Balance Sheet doesn't balance):
  → Check WCSchedule → BalSheet links (AR, Inventory, AP)
  → Check DepnSched → BalSheet Net PP&E link
  → Check DebtSched → BalSheet LT Debt + Current Debt links
  → Check Retained Earnings corkscrew: Prior RE + NI + SBC - Dividends = Ending RE
  → Verify Common Stock/APIC hasn't been hardcoded

  ✗ Cash (CF ending cash ≠ BS cash):
  → Verify CashFlow ending cash formula links to prior period correctly (corkscrew)
  → Verify BalSheet cash = CashFlow ending cash (green link, not hardcode)
  → Check for double-counted cash flows in CFO / CFI / CFF

  ✗ NI (Net Income inconsistent IS vs CF):
  → CashFlow row 1 must be a green link to IncStmt Net Income — never hardcoded
  → Check for tax sign error: tax must always be positive (expense)

  ✗ RE (Retained Earnings roll-forward fails):
  → Confirm: Prior_RE + NI + SBC - Dividends = Ending_RE
  → SBC must be added (not subtracted) — it increases APIC/equity
  → Check for any hardcoded RE values in projection years

  ✗ Equity (equity financing tie-out fails):
  → Verify ΔCommon Stock/APIC on BS = Equity Issuance in CFF
  → Check Year 0 equity: equity raised must equal opening equity capital Year 1

  ✗ NOL (DTA doesn't tie to BS):
  → Verify NOLSchedule DTA = Ending_NOL_Balance * TaxRate
  → Verify BalSheet DTA links to NOLSchedule (not hardcoded)
  → Check NOL utilization: must be ≤ MIN(Beginning NOL, EBT * 0.80)

  ✗ Hierarchy (scenario ordering invalid):
  → Return to ScenarioPlan tab, Section C2 hierarchy checks
  → Adjust Bear/Base/Bull assumption inputs until hierarchy holds
  → Common issue: Bear WACC too low relative to Base — raises Bear EV above Base

STEP 3: Fix the underlying issue at source (never fix symptoms — always fix the formula)

STEP 4: Return to checks section, confirm all ✓ before proceeding

STEP 5: Re-run recalc.py to confirm zero errors after fix
```

### Master check formula (add to Cover tab)
```python
# Aggregate all section statuses into a single master check
ws_cover['E30'] = '=IF(COUNTIF(check_range,"✗*")=0,"✓ ALL CHECKS PASS","✗ ERRORS — REVIEW CashFlow CHECKS")'
ws_cover['E30'].font = Font(color="008000")  # Green when passing; add conditional format for red on ✗
```

---

## Phase 22 — Final Delivery Sequence (Complete)

Execute in this exact order every time:

```
STEP 0:  Detect environment — Office JS Add-in vs standalone .xlsx (Phase 2b)
STEP 1:  Extract all data from uploaded documents (Phase 1)
STEP 1b: Checkpoint 1 — show extraction summary, confirm with user (Phase 2c)
STEP 2:  Create workbook, all 19 sheets (+NOLSchedule if needed), apply tab colors (Phase 15)
STEP 2b: Identify named ranges in template if applicable (Assumptions, Phase 3)
STEP 3:  Build Historicals — all blue inputs with source comments (Phase 8)
STEP 3b: Checkpoint 2 — show historicals, confirm balance checks ✓ (Phase 2c)
STEP 4:  Build Assumptions — all drivers, CHOOSE scenario toggle, named ranges (Phase 3)
STEP 5:  Build IncStmt — hist links Historicals; proj formula-driven; SBC line item (Phase 3)
STEP 5b: Checkpoint 3 — show projected IS subtotals, confirm (Phase 2c)
STEP 6:  Build DepnSched — corkscrew + waterfall (Phase 3)
STEP 7:  Build WCSchedule — DSO/DPO/DIO driven (Phase 3)
STEP 7b: Build NOLSchedule — NOL roll-forward, DTA, 80% cap — if EBT < 0 in any year (Tab 10b)
STEP 8:  Build DebtSched — corkscrew per tranche + revolver (Phase 3)
STEP 9:  Build BalSheet — all green links from schedules; RE corkscrew includes SBC (Phase 3 + 16)
STEP 9b: Checkpoint 4 — show BS balance check all years ✓ (Phase 2c)
STEP 10: Build CashFlow — indirect method; SBC add-back; all green links (Phase 3 + 16)
STEP 10b: Checkpoint 5 — show cash tie-out all years ✓ (Phase 2c)
STEP 11: Enable iterative calculation for revolver circularity (Phase 16)
STEP 12: Verify ALL 3-statement checks ✓ — BS / Cash / NI / RE / Equity / NOL / Hierarchy (Phase 16)
STEP 12b: Run Quick Debug Workflow if any ✗ found (Phase 24)
STEP 13: Build WACC — Hamada + CAPM + calculate_beta() helper (Phase 3 + TAB 11)
STEP 14: Build RatioAnalysis — all green links; add covenant compliance G/Y/R (Phase 3)
STEP 15: Build DCF — FCFF + Gordon Growth + Exit Multiple + equity bridge (Phase 3)
STEP 16: Build Sensitivity — pre-calculate matrix, heatmap + Tornado chart (Phase 18)
STEP 17: Build MonteCarlo — run_monte_carlo(), populate results + charts (TAB 15)
STEP 18: Build ScenarioPlan — Bear/Base/Bull + probability-weighted EV + hierarchy checks (TAB 16)
STEP 19: Build CompsAnalysis — trading + precedent transactions (Phase 17)
STEP 20: Build FootballField — links DCF, Monte Carlo P5/P50/P95, Comps, Scenarios (TAB 17)
STEP 21: Build Dashboard — green links + native charts + covenant status (Phase 7 + 9)
STEP 21b: Checkpoint 6 — show valuation outputs, confirm before delivery (Phase 2c)
STEP 22: Build OnePager — single-page profile, all green links (Phase 15)
STEP 23: Build Cover — model checks incl. master ✓/✗, TOC, disclaimer (Phase 11 + 24)
STEP 24: Apply tab colors to all sheets (Phase 15)
STEP 25: Apply print setup to all sheets (Phase 19)
STEP 26: Apply number formats to all cells (Phase 13)
STEP 27: Scan for partial inputs — must return zero (Phase 21)
STEP 28: Run recalc.py — must return zero errors (Phase 5)
STEP 29: Run structural checks — must all pass (Phase 14)
STEP 30: Run 3-statement checks — all ✓ (Phase 16)
STEP 31: Validate Monte Carlo convergence — n=1,000 vs n=5,000 mean within 2%
STEP 32: Validate scenario probabilities sum to 100%
STEP 33: Validate scenario hierarchy (Bull > Base > Bear for NI/EBITDA/FCF; inverse for leverage)
STEP 34: Validate covenant compliance table — all covenants showing 🟢 or flag warnings
STEP 35: Save to /mnt/user-data/outputs/<Company>-Financial-Model.xlsx
STEP 36: Call present_files
STEP 37: Deliver summary (company, years, DCF price, valuation range, Monte Carlo P50, sources)
```

### Summary output format
```
Model built for: [Company Name]
Historical period: FY[XXXX] – FY[XXXX] ([N] years)
Projection period: FY[XXXX] – FY[XXXX] ([N] years)

KEY OUTPUTS (Base Case):
  DCF Implied Share Price (Gordon Growth):  $XX.XX
  DCF Implied Share Price (Exit Multiple):  $XX.XX
  Football Field Range:                     $XX.XX – $XX.XX
  EV/EBITDA (implied):                      X.Xx
  Net Debt / EBITDA:                        X.Xx

MONTE CARLO RESULTS (N iterations):
  Mean EV:                $X,XXX M
  P50 (Median) EV:        $X,XXX M
  P5 – P95 Range:         $X,XXX M – $X,XXX M
  Prob(EV > Target EV):   XX.X%
  Value at Risk (5%):     $X,XXX M

SCENARIO ANALYSIS:
  Bear Case EV:           $X,XXX M  (XX% probability)
  Base Case EV:           $X,XXX M  (XX% probability)
  Bull Case EV:           $X,XXX M  (XX% probability)
  Probability-Weighted EV:$X,XXX M

DATA SOURCES:
  [List every document used with year and page references]

ASSUMPTIONS:
  Revenue CAGR (proj):  X.X%
  EBITDA Margin (NTM):  XX.X%
  WACC:                 X.X%
  Terminal Growth Rate: X.X%
  Exit Multiple:        X.Xx

NOTES:
  [Flag any missing data, estimates used, or limitations]
  [Flag if Monte Carlo convergence check failed]
  [Flag if Bear/Base/Bull probabilities were defaulted]
```
