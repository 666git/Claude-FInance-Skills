Investment Research — Hedge Fund Stock Pitch

Produces an institutional-quality, hedge fund-style stock pitch. Every point is supported by data from the financial model. No speculation. No fluff. Each section earns its place or gets cut.

HARD GATE — Financial Model Required

Before doing anything else, check:

Has the user completed a financial model using the financial-model skill?

Look for evidence of:

DCF implied share price
Football field valuation range
EV/EBITDA multiple
WACC and terminal growth rate
3-statement projections (revenue, EBITDA, FCF)
Comparable company analysis

If NO financial model exists:

Stop. Do not proceed.

Tell the user:

"This skill requires a completed financial model and valuation before running.
The investment thesis, price target, and risk/reward are all anchored to the model outputs.

Please run the financial-model skill first:
→ Provide the company's financial statements, 10-K/annual report, or earnings data
→ Build the 3-statement model, DCF, and comps
→ Return here with the model outputs

Once the model is complete, I'll convert it into a full hedge fund pitch."

If YES — model exists: Extract these exact outputs and proceed:

FROM THE FINANCIAL MODEL:
□ DCF Implied Share Price: $______
□ Football Field Range: $______ – $______
□ Current Share Price: $______  (search if not provided)
□ Upside to DCF Target: ______%
□ EV/EBITDA (NTM): ______x   vs. Comps: ______x
□ Revenue CAGR (projected): ______%
□ EBITDA Margin (NTM): ______%
□ WACC: ______%
□ Terminal Growth Rate: ______%
□ Net Debt / EBITDA: ______x
□ FCF Yield (NTM): ______%
Phase 1 — Research Layer

The financial model gives you the numbers. Now build the qualitative layer.

Step 1: Confirm Current Market Data

Search for:

Current share price and market cap
52-week high/low
Average daily volume
Short interest %
Analyst consensus (Buy/Hold/Sell split) and median price target
Insider ownership %
Recent news (last 30 days)
Search queries:
"[Company] stock price market cap today"
"[Company] analyst price target consensus 2025"
"[Company] short interest float"
"[Company] insider ownership"
"[Company] news 2025"
Step 2: Business Quality Assessment

Research and score each dimension (1–5):

Dimension	Score	Evidence
Revenue predictability	/5	Recurring vs. transactional
Pricing power	/5	Can they raise prices without losing volume?
Switching costs	/5	How hard is it for customers to leave?
Network effects	/5	Does value increase with more users?
Cost advantages	/5	Structural cost edge vs. competitors
Management quality	/5	Track record, capital allocation, skin in game
Balance sheet strength	/5	Net cash or manageable leverage

Total Business Quality Score: ___/35 → 28–35: Exceptional (deserves premium multiple) → 21–27: High quality (market multiple appropriate) → 14–20: Average (discount warranted) → Below 14: Avoid or short candidate

Step 3: Competitive Moat Classification

Classify the moat using Porter + Buffett framework:

Read references/moat-framework.md for detailed criteria.

Select primary moat type:

Cost Leadership — structurally cheaper to produce/deliver
Differentiation — product/brand commands premium
Switching Costs — customers locked in (contracts, integrations, habits)
Network Effects — value compounds with scale
Intangible Assets — patents, licenses, regulatory approvals, brand
Efficient Scale — natural monopoly in niche market
No Moat — commoditised, easily replicable

State: moat type, width (wide/narrow/none), and trend (widening/stable/eroding)

Step 4: Catalyst Identification

Identify 2–4 specific, time-bound catalysts that will close the gap between current price and intrinsic value. Each catalyst must be:

Specific (not vague like "earnings growth")
Time-bound (Q2 2025, within 12 months, etc.)
Quantifiable impact (what does it add to EPS/EBITDA?)

Catalyst types to research:

Earnings catalysts:   margin expansion, new product launch, price increase
Corporate actions:    buyback announcement, dividend initiation, M&A
Regulatory:          approval, deregulation, contract award
Market:              sector re-rating, index inclusion, institutional discovery
Management:          new CEO, activist investor, strategy change
Step 5: Management Assessment

Research:

CEO tenure and track record at this and prior companies
Capital allocation history (acquisitions, buybacks, dividends — value-creating?)
Compensation structure — aligned with shareholders?
Insider buying/selling trend (last 12 months)
Ownership stake (founders still involved?)
Any governance red flags (related party transactions, excessive dilution)
Phase 2 — The Pitch Document

Output is a .docx file structured exactly like a hedge fund pitch. Every section is bullet-point driven. No paragraphs. No prose. Points only.

PITCH DOCUMENT STRUCTURE
━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━
[COMPANY NAME] ([TICKER]) — [LONG / SHORT]
Price: $XX.XX | Target: $XX.XX | Upside: XX%
Market Cap: $XB | Date: [Today]
━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━

1. THE THESIS (3 bullets maximum — the entire idea in 3 lines)
   • [Core reason this is mispriced]
   • [What the market is missing]
   • [What changes to prove you right]

2. BUSINESS SNAPSHOT
   • What they do: [one line — no corporate speak]
   • Revenue model: [how they make money]
   • Market: [TAM, position, share]
   • Moat: [type + width + trend]
   • Business quality score: [X/35 — with 1-line rationale]

3. WHY NOW — CATALYSTS
   • Catalyst 1: [Specific event] → Expected [date] → +$X.XX EPS impact
   • Catalyst 2: [Specific event] → Expected [date] → [impact]
   • Catalyst 3: [Specific event] → Expected [date] → [impact]

4. FINANCIAL SUMMARY (from model — all figures model-sourced)
   ┌─────────────────┬──────────┬──────────┬──────────┐
   │                 │ FY[N-1]  │ FY[N]E   │ FY[N+1]E │
   ├─────────────────┼──────────┼──────────┼──────────┤
   │ Revenue ($M)    │          │          │          │
   │ Growth %        │          │          │          │
   │ EBITDA ($M)     │          │          │          │
   │ EBITDA Margin % │          │          │          │
   │ EPS ($)         │          │          │          │
   │ FCF ($M)        │          │          │          │
   │ FCF Yield %     │          │          │          │
   └─────────────────┴──────────┴──────────┴──────────┘

5. VALUATION
   • DCF (WACC: X.X%, TGR: X.X%): $XX.XX/share
   • EV/EBITDA (NTM): X.Xx vs. comps at X.Xx → [premium/discount justified because...]
   • P/E (NTM): X.Xx vs. sector at X.Xx
   • Football Field: $XX.XX – $XX.XX
   • Current price: $XX.XX → [X%] discount to intrinsic value

   UPSIDE CASE:   $XX.XX (+XX%) — if [specific assumption]
   BASE CASE:     $XX.XX (+XX%) — model base case
   DOWNSIDE CASE: $XX.XX (-XX%) — if [specific risk materialises]

   RISK/REWARD:  [X]:1 upside:downside

6. WHAT THE MARKET IS MISSING
   • [Specific mispricing or overlooked factor #1]
   • [Specific mispricing or overlooked factor #2]
   • [Why consensus is wrong or too conservative]

7. MANAGEMENT & CAPITAL ALLOCATION
   • CEO: [Name, tenure, track record — 1 line]
   • Insider ownership: [X%] — [bullish/neutral/bearish signal]
   • Capital allocation: [buybacks/dividends/M&A history — 1 line verdict]
   • Red flags: [any governance concerns or NONE]

8. RISKS & MITIGANTS
   ┌───────────────────────────┬────────────┬────────────────────────────┐
   │ Risk                      │ Severity   │ Mitigant                   │
   ├───────────────────────────┼────────────┼────────────────────────────┤
   │ [Risk 1]                  │ High/Med/Low│ [Why it's manageable]      │
   │ [Risk 2]                  │            │                            │
   │ [Risk 3]                  │            │                            │
   │ [Thesis-killing risk]     │ HIGH       │ [Monitor: X metric]        │
   └───────────────────────────┴────────────┴────────────────────────────┘

9. WHAT BREAKS THE THESIS
   • If [X happens], exit the position — this invalidates the thesis
   • If [Y metric] falls below [Z], re-evaluate
   • Timeline: if price target not approached within [N] months, reassess

10. POSITIONING RECOMMENDATION
    • Recommendation: [BUY / SELL SHORT / AVOID]
    • Suggested position size: [Core (5–10%) / Satellite (2–4%) / Monitor only]
    • Suggested entry: [current / wait for $XX.XX]
    • Stop loss: $XX.XX (-X% from entry)
    • Price target: $XX.XX
    • Time horizon: [6 / 12 / 18 / 24 months]
    • Expected return: +XX% (base) / +XX% (bull) / -XX% (bear)

11. KEY METRICS TO TRACK
    • [Metric 1]: Watch for [threshold] — report quarterly
    • [Metric 2]: Leading indicator of [thesis element]
    • [Metric 3]: Early warning of thesis failure

━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━
SOURCES: [Financial model] + [list all research sources]
PREPARED: [Date] | All figures in USD unless stated
⚠️ For informational purposes only. Not investment advice.
━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━
Phase 3 — DOCX Creation Rules
javascript
const { Document, Packer, Paragraph, TextRun, Table, TableRow, TableCell,
        HeadingLevel, AlignmentType, BorderStyle, WidthType,
        ShadingType, LevelFormat } = require('docx');
const fs = require('fs');
Page Setup — Pitch uses compact margins for density
javascript
sections: [{
  properties: {
    page: {
      size: { width: 12240, height: 15840 },
      margin: { top: 720, right: 1080, bottom: 720, left: 1080 }
    }
  }
}]
Style Rules
Title block: Company name in 18pt bold, ticker and recommendation in 14pt
Section headers: 11pt bold, dark navy (hex: 1F3864), no heading style — use TextRun bold
Body bullets: 10pt Calibri, hanging indent 360, bullet via LevelFormat.BULLET
Tables: Zebra striping — alternate rows ShadingType.CLEAR with hex F2F2F2
Numbers: Right-aligned in all table cells
Red/Green: Use for bear/bull price targets — red hex C00000, green hex 375623
NEVER use \n — separate Paragraphs only
NEVER unicode bullets — LevelFormat.BULLET only
ALWAYS WidthType.DXA for table widths
Validate before delivery — zero errors required
Numbering Config
javascript
numbering: {
  config: [{
    reference: "pitch-bullets",
    levels: [{
      level: 0,
      format: LevelFormat.BULLET,
      text: "\u2022",
      alignment: AlignmentType.LEFT,
      style: { paragraph: { indent: { left: 540, hanging: 360 } } }
    }]
  }]
}
Validation (mandatory)
bash
python scripts/office/validate.py output.docx

Fix all errors before delivery. Never deliver a broken file.

Phase 4 — Quality Standards
The Hedge Fund Test

Before delivering, ask: Would a portfolio manager at a serious fund act on this pitch?

A pitch passes if:

[ ] Thesis fits in 3 bullets — if not, it's not clear enough
[ ] Every number traces back to the financial model
[ ] Catalysts are specific and time-bound — not vague
[ ] Risk/reward ratio explicitly stated
[ ] Thesis-killer clearly identified
[ ] Position sizing recommendation included
[ ] "What the market is missing" section is non-obvious
[ ] Moat assessment is specific — not generic
[ ] Management verdict is evidence-based
[ ] All current market data verified via web search
[ ] Document validates without errors
What Gets Cut

If any of these appear — cut immediately:

❌ "The company has a strong track record..." (vague)
❌ "Revenue is expected to grow..." without a specific number
❌ "Management is experienced..." without evidence
❌ Any bullet longer than 2 lines
❌ Any section that repeats information from another section
❌ Analyst consensus cited as a reason to buy — that's not research
Phase 5 — Delivery
Save to /mnt/user-data/outputs/[TICKER]-Stock-Pitch.docx
Call present_files
In chat, state in exactly this format:
[TICKER] — [LONG/SHORT]
Price: $XX.XX → Target: $XX.XX (+XX%)
Thesis in one line: [The single most important idea]
Key risk: [The one thing that could kill the trade]
Risk/Reward: [X]:1
Data Inputs — What You Need vs. What to Search
Data Point	Source	If Missing
DCF price, football field	Financial model (required)	Cannot proceed — model first
Current share price	Web search	Search "[ticker] stock price"
Analyst consensus	Web search	Search "[company] analyst price target"
Short interest	Web search	Search "[ticker] short interest"
Insider ownership	Web search	Search "[company] insider ownership"
Moat evidence	User input + web search	Ask user or research competitors
Catalyst details	User input + web search	Ask user: "What do you see as the catalyst?"
Management track record	Web search	Search "[CEO name] track record"
Industry dynamics	Web search	Search "[industry] outlook 2025"

If the user says "search for it" — search. If they say "I'll provide it" — wait. Never invent data.

Reference Files

Read when needed:

references/moat-framework.md — Detailed moat scoring criteria with examples
references/risk-taxonomy.md — Full risk classification: business, financial, regulatory, macro
