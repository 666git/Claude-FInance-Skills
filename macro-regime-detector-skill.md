---
name: macro-regime-detector
description: >
  Identifies the current macroeconomic regime (Goldilocks / Reflation / Stagflation / Deflation)
  for any geography — US, Eurozone, China, Japan, UK, India, GCC/Middle East, EM bloc, or Global
  Composite — then maps it to asset class implications, sector rotations, factor exposures, and
  transition risk. Use for: macro regime, economic cycle, asset allocation by macro environment,
  sector rotation, growth vs inflation quadrant, regime shift, regime-based investing, inflation vs
  growth outlook, macro overlay, factor tilts, or any research/modeling task needing macro context.
  ALWAYS use before building any macro-aware financial model or research report.
---

# Macro Regime Detector — Global Edition

Covers: **US · Eurozone · China · Japan · UK · India · GCC/Middle East · EM Bloc · Global Composite**

---

## Step 0 — Clarify Scope

Before scoring, confirm two things (infer from context if obvious; ask only if unclear):

1. **Geography**: US | Eurozone | China | Japan | UK | India | GCC | EM Composite | Global Composite | Custom (specify)
2. **Output use**: Portfolio allocation | Research report | Financial model input | Trading strategy | Macro briefing

For **Global Composite**, score all major blocs and synthesise into one global reading.

---

## Step 1 — Select the Correct Signal Set

Each geography has its own signal architecture. Load the relevant reference file only when needed:

| Geography | Reference file | Primary PMI | Inflation measure | Central bank |
|-----------|---------------|-------------|-------------------|--------------|
| **US** | Built into Step 2 | ISM Mfg + Services | CPI / Core PCE | Fed (FOMC) |
| **Eurozone** | `references/geo-eurozone.md` | S&P Global EZ Composite | HICP / HICPX | ECB |
| **China** | `references/geo-china.md` | NBS Mfg PMI + Caixin PMI | CPI + PPI | PBOC |
| **Japan** | `references/geo-japan.md` | Jibun Bank PMI / Tankan | CPI core-core | BOJ |
| **UK** | `references/geo-uk.md` | S&P Global UK PMI | CPI / Services CPI | BOE |
| **India** | `references/geo-india.md` | S&P Global India PMI | India CPI / WPI | RBI |
| **GCC/Middle East** | `references/geo-gcc.md` | S&P Global UAE+KSA PMI | CPI + oil price | SAMA / UAE CB |
| **EM Composite** | `references/geo-em.md` | JPM EM Composite PMI | EM CPI ex-China | EM central banks |
| **Global Composite** | All files | JPM Global PMI | Global CPI | G10 central banks |

For the **US**, proceed with Step 2 directly (signals embedded below).
For all other geographies, read the relevant reference file and apply the same scoring logic.

---

## Step 2 — Score Growth and Inflation Axes (US — Embedded)

### US Core 12 Signals

**Growth Axis (G-score: −3 to +3)**

| Signal | Source | Bullish (+1) | Bearish (−1) |
|--------|--------|-------------|-------------|
| ISM Mfg PMI | ISM.org | >52 + rising | <48 + falling |
| ISM Services PMI | ISM.org | >53 + rising | <50 + falling |
| Nonfarm Payrolls | BLS | >150k + stable | <75k or declining trend |
| Conference Board LEI | Conference Board | +6m change positive ×2 | +6m change negative ×2 |
| Atlanta Fed GDPNow | Atlanta Fed | >2.0% SAAR | <0.5% SAAR |
| 10Y–2Y Yield Spread | FRED (T10Y2Y) | Positive (uninverted) | <−50bp deeply inverted |

**Inflation Axis (I-score: −3 to +3)**

| Signal | Source | Rising (+1) | Falling (−1) |
|--------|--------|------------|------------|
| CPI YoY (headline) | BLS | >3.5% or rising MoM | <2.0% or falling MoM |
| Core PCE YoY | BEA | >2.5% or rising | <2.0% or falling |
| 5Y5Y Breakeven (T5YIFR) | FRED | >2.5% | <2.0% |
| PPI Final Demand YoY | BLS | >4% or accelerating | <2% or decelerating |
| CRB Commodity Index | Reuters | Rising 2-month trend | Falling 2-month trend |
| Avg Hourly Earnings YoY | BLS | >4.5% | <3.5% |

**Score interpretation:**
- G ≥ +2 → Growth Accelerating ↑ | G −1 to +1 → Stable → | G ≤ −2 → Decelerating ↓
- I ≥ +2 → Inflation Rising ↑ | I −1 to +1 → Stable → | I ≤ −2 → Falling ↓

**For all other geographies**: Apply equivalent logic using signals from the relevant reference file. The scoring methodology (threshold-based, +1/0/−1 per signal, sum to axis score) is identical across all geographies — only the signals and thresholds differ.

---

## Step 3 — Classify the Regime

```
                    INFLATION RISING ↑
                           |
      STAGFLATION          |        REFLATION
    (G ↓, I ↑)             |      (G ↑, I ↑)
   G < 0,  I > 0           |    G > 0,  I > 0
                           |
GROWTH ←───────────────────┼───────────────────→ GROWTH
DECELERATING               |              ACCELERATING
                           |
      DEFLATION            |       GOLDILOCKS
    (G ↓, I ↓)             |      (G ↑, I ↓)
   G < 0,  I < 0           |    G > 0,  I < 0
                           |
                    INFLATION FALLING ↓
```

### Regime Reference Table

| Regime | G-axis | I-axis | Core Characteristics |
|--------|--------|--------|----------------------|
| **Goldilocks** | ↑ | ↓ | Growth above trend, inflation contained/falling. Most common (~40% of time). Best for equities, credit, growth assets. |
| **Reflation** | ↑ | ↑ | Growth hot + inflation accelerating. Commodities, cyclicals, EM shine. Central banks begin tightening. |
| **Stagflation** | ↓ | ↑ | Growth slowing + inflation rising. Most destructive regime. Only gold, cash, short bonds hold up. |
| **Deflation** | ↓ | ↓ | Both falling. Long bonds rally hard. Defensive equities. Crisis/recession risk elevated. |

**Confidence levels:**
- **High** — ≥4 of 6 signals clearly aligned per axis
- **Medium** — 3 of 6 aligned; some conflicting signals
- **Low / Transitional** — <3 aligned; regime change likely underway

**Lifecycle stage:**
- **Early** — <2 months confirmation; uncertainty high
- **Mid** — 3–6 months; highest-conviction phase; trade with full size
- **Late** — Leading indicators diverging from coincident; transition within 1–3 months

---

## Step 4 — Global Composite Regime (when geography = Global)

When asked for a **Global** view, score each major bloc separately, then weight:

| Bloc | GDP Weight (approx.) | Regime | Score |
|------|---------------------|--------|-------|
| US | 26% | [detect] | |
| Eurozone | 15% | [detect] | |
| China | 18% | [detect] | |
| Japan | 4% | [detect] | |
| UK | 3% | [detect] | |
| India | 4% | [detect] | |
| Rest of EM | 20% | [detect] | |
| GCC + Other | 10% | [detect] | |

**Global G-score** = GDP-weighted average of all bloc G-scores
**Global I-score** = GDP-weighted average of all bloc I-scores

Synthesise into a single **Global Regime** classification with a **divergence note** (e.g., "US in Goldilocks, China in Deflation — global composite = Mild Goldilocks with deflation spillover risk").

Use JPM Global Composite PMI and Global CPI as sanity checks on the bottom-up aggregate.

---

## Step 5 — Asset Class Priority Matrix

### Universal Asset Class Matrix

| Asset Class | Goldilocks | Reflation | Stagflation | Deflation |
|-------------|-----------|-----------|-------------|-----------|
| **Equities — broad** | ✅ OW | ✅ OW | ❌ UW | ⚠️ N→UW |
| **Growth stocks (tech)** | ✅ Strong OW | ⚠️ N | ❌ Strong UW | ⚠️ N |
| **Value stocks** | ⚠️ N | ✅ OW | ⚠️ N | ❌ UW |
| **Small caps** | ✅ OW | ✅ OW | ❌ UW | ❌ UW |
| **Long-duration bonds** | ✅ OW | ❌ UW | ❌ Strong UW | ✅ Strong OW |
| **Short-duration bonds** | ⚠️ N | ⚠️ N | ✅ OW | ⚠️ N |
| **TIPS / Inflation-linked** | ⚠️ N | ✅ OW | ✅ OW | ❌ UW |
| **IG Credit** | ✅ OW | ⚠️ N | ❌ UW | ⚠️ N |
| **HY Credit** | ✅ OW | ✅ OW | ❌ Strong UW | ❌ UW |
| **Gold** | ⚠️ N | ✅ OW | ✅ Strong OW | ✅ OW |
| **Commodities — broad** | ⚠️ N | ✅ Strong OW | ✅ OW | ❌ Strong UW |
| **Energy (oil/gas)** | ⚠️ N | ✅ Strong OW | ✅ OW | ❌ UW |
| **USD (DXY)** | ⚠️ N | ❌ UW | ✅ OW | ✅ OW |
| **EM equities** | ✅ OW | ✅ OW | ❌ UW | ❌ UW |
| **EM local bonds** | ✅ OW | ⚠️ N | ❌ UW | ⚠️ N |
| **REITs** | ✅ OW | ⚠️ N | ❌ UW | ❌ UW |
| **Cash** | ⚠️ N | ⚠️ N | ✅ OW | ⚠️ N |
| **Bitcoin / Crypto** | ✅ OW | ✅ OW | ❌ UW | ❌ UW (early) / ✅ (late easing) |

### Geography-Specific Tilts (apply on top of universal matrix)

**GCC/Middle East — Special modifier:**
- All regimes: Oil price direction overrides equity signal for GCC equities (Tadawul, DFM, ADX)
- Goldilocks + high oil: GCC equities Strong OW (double boost)
- Stagflation + high oil: GCC equities ⚠️ N (oil boost offsets global growth drag)
- Deflation + low oil: GCC equities ❌ Strong UW (fiscal squeeze + valuation compression)
- GCC currencies (SAR, AED) are USD-pegged — FX regime is irrelevant; use oil fiscal breakeven instead

**China — Special modifier:**
- China is driven by credit impulse (TSF/Total Social Financing), not just PMI
- PBOC easing cycle + rising TSF → treat as Reflation regardless of CPI (China has structural deflation risk)
- Property sector distress modifies the regime toward Deflation even when PMI is neutral

**Japan — Special modifier:**
- BOJ rate cycle now matters (exit from YCC 2024 onwards)
- Japan Reflation = rare event (structurally deflationary for 30 years); when real, it's powerful for Japanese equities
- JPY is a funding currency: strength = global risk-off; weakness = carry trade / global Goldilocks

**EM Composite — Special modifier:**
- USD direction is the meta-regime for EM: weak USD = Goldilocks/Reflation for EM; strong USD = Stagflation/Deflation for EM regardless of local conditions
- Commodity-exporting EM (Brazil, South Africa, Russia, GCC) benefit from Reflation globally even if domestic economy is mixed

---

## Step 6 — Sector Rotation Map (Universal + Regional)

### US GICS Sector Rankings by Regime

| Sector | Goldilocks | Reflation | Stagflation | Deflation |
|--------|-----------|-----------|-------------|-----------|
| Technology | 🥇 #1 | #4 | #10 | #5 |
| Consumer Discretionary | 🥈 #2 | #5 | #11 | #8 |
| Financials | #3 | #3 | #8 | #9 |
| Industrials | #4 | 🥈 #2 | #9 | #10 |
| Energy | #8 | 🥇 #1 | 🥈 #2 | #11 |
| Materials | #7 | 🥉 #3 | #3 | #12 |
| Real Estate | #5 | #7 | #7 | #7 |
| Health Care | #9 | #9 | 🥇 #1 | 🥉 #3 |
| Utilities | #11 | #11 | #4 | 🥈 #2 |
| Consumer Staples | #10 | #10 | #5 | 🥇 #1 |
| Communication Services | #6 | #8 | #6 | #6 |

### Eurozone Sector Adjustments (vs US ranking)
- **Goldilocks**: Financials ranks higher (#1 or #2) — European banks are rate-sensitive with high operating leverage
- **Reflation**: Industrials and Auto (Stellantis, BMW, Volkswagen) outperform — Germany's export-led economy amplifies
- **Stagflation**: European energy (ENI, Shell, TotalEnergies) holds better than US due to integrated upstream exposure
- **Deflation**: European defensives (Nestlé, Unilever, Roche, Novartis) are top global safe havens

### China Sector Logic (A-shares / H-shares)
- **Growth proxy**: CSI 300 broadly tracks NBS Manufacturing PMI direction
- **Goldilocks / Reflation**: Consumer discretionary (JD, Alibaba, Meituan), industrial metals (CNOOC, Chalco)
- **Deflation risk**: Technology and consumption names underperform; state-owned enterprises (SOEs) outperform due to policy support
- **Policy-driven**: Always add "SOE / CSRC directive" as override — Chinese policy can reverse regime implications quickly

### GCC Sector Logic
- **Oil up (any regime)**: Saudi Aramco, SABIC, Emaar, banks (Al Rajhi, FAB) all benefit from fiscal space
- **Oil down (any regime)**: Diversified plays (logistics, tourism, tech Vision 2030 names) relative outperform
- **Infrastructure mega-projects** (NEOM, Dubai Expo legacy) are regime-agnostic — driven by sovereign capex

---

## Step 7 — Factor Exposure Guide

| Factor | Goldilocks | Reflation | Stagflation | Deflation |
|--------|-----------|-----------|-------------|-----------|
| **Momentum** | ✅ Strong | ✅ OW | ❌ Avoid | ✅ OW |
| **Quality / Profitability** | ✅ OW | ⚠️ N | ✅ Strong | ✅ Strong |
| **Value** | ⚠️ N | ✅ OW | ⚠️ N | ❌ Avoid |
| **Size (small cap)** | ✅ OW | ✅ OW | ❌ UW | ❌ UW |
| **Low Volatility / Min Vol** | ❌ UW | ❌ UW | ✅ OW | ✅ OW |
| **Growth** | ✅ Strong | ⚠️ N | ❌ UW | ⚠️ N |
| **High Dividend** | ⚠️ N | ✅ OW | ✅ OW | ⚠️ N |
| **Carry (FX)** | ✅ OW | ✅ OW | ❌ Avoid | ❌ Avoid |

**Note**: During Stagflation, factor premiums (quality, low-vol) remain positive even when beta returns are negative — confirmed by AQR research (1875–2022 sample). This is the most important factor insight for institutional risk management.

---

## Step 8 — Transition Risk Monitor

**Always assess lifecycle + transition risk. These are the five most reliable transition signals:**

| Signal | What it warns | Lead time |
|--------|--------------|-----------|
| PMI crossing 50 (either direction) | Growth axis flip | 1–3 months |
| CPI direction change ×2 consecutive months | Inflation axis flip | 2–4 months |
| Yield curve inverting/uninverting | Recession / recovery within | 6–18 months |
| HY OAS spike >200bp in <3 months | Deflation / credit crunch | 0–6 months |
| Equity-bond correlation turning positive | Stagflation signal | Current regime |

**Most likely transition paths (historical probabilities, 1962–2024):**

```
Goldilocks → Reflation   (20%) — if growth stays hot, inflation picks up
Goldilocks → Deflation   (17%) — if growth cracks before inflation rises
Reflation  → Stagflation (30%) — if central banks overtighten, growth cracks
Reflation  → Goldilocks  (25%) — if inflation cools without killing growth
Stagflation→ Deflation   (50%) — central banks crush demand; rarest exit
Deflation  → Reflation   (55%) — fiscal/QE stimulus fires; most explosive rally trigger
```

---

## Step 9 — Structured Output Format

Deliver every regime analysis in this exact order:

### 1. Signal Scorecard
Table of all signals collected: signal name | current reading | direction | vote (+1/0/−1)

### 2. Regime Verdict Box
```
┌────────────────────────────────────────────┐
│ GEOGRAPHY:   [e.g., United States]          │
│ REGIME:      [Goldilocks / Reflation /      │
│               Stagflation / Deflation]      │
│ G-SCORE:     [x/6]   Growth:    [↑ / → / ↓]│
│ I-SCORE:     [x/6]   Inflation: [↑ / → / ↓]│
│ CONFIDENCE:  [High / Medium / Low]          │
│ LIFECYCLE:   [Early / Mid / Late]           │
│ TRANSITION:  [Low / Elevated / High risk]   │
└────────────────────────────────────────────┘
```

### 3. Asset Class Matrix (OW / N / UW)
Present the universal table with any geography-specific tilts applied.

### 4. Top 3 Sectors OW / Top 3 Sectors UW

### 5. Factor Tilts (2–3 key calls)

### 6. Transition Watchlist (2–3 specific signals to monitor with explicit triggers)

### 7. Modeling Data Block (JSON — always include for research/model use)

```json
{
  "geography": "United States",
  "regime": "Goldilocks",
  "g_score": 3,
  "i_score": -2,
  "confidence": "High",
  "lifecycle": "Mid",
  "transition_risk": "Low",
  "eq_premium_adj": "+1.5%",
  "bond_duration_bias": "Long",
  "commodity_bias": "Neutral",
  "gold_bias": "Neutral",
  "usd_bias": "Neutral",
  "top_sectors": ["Technology", "Consumer Discretionary", "Financials"],
  "avoid_sectors": ["Energy", "Utilities", "Consumer Staples"],
  "top_factors": ["Momentum", "Growth", "Quality"],
  "avoid_factors": ["Low Volatility", "Value"],
  "key_watch": "ISM Services PMI below 50 OR CPI re-acceleration above 3.5%",
  "transition_probability_next_3m": {
    "stay_goldilocks": "55%",
    "to_reflation": "20%",
    "to_deflation": "17%",
    "to_stagflation": "8%"
  }
}
```

For **Global Composite** output, include one JSON block per bloc plus a `"global_composite"` summary block.

---

## Reference Files

Read these files when deeper data is needed for a specific geography:

| File | When to read |
|------|-------------|
| `references/geo-eurozone.md` | Any Eurozone, EU, ECB, EUR, German, French analysis |
| `references/geo-china.md` | Any China, PBOC, RMB, A-shares, H-shares, TSF analysis |
| `references/geo-japan.md` | Any Japan, BOJ, JPY, Nikkei, Topix, Tankan analysis |
| `references/geo-uk.md` | Any UK, BOE, GBP, FTSE, gilts analysis |
| `references/geo-india.md` | Any India, RBI, INR, Nifty, Sensex, GST analysis |
| `references/geo-gcc.md` | Any UAE, Saudi Arabia, GCC, MENA, oil sovereign, Tadawul, DFM analysis |
| `references/geo-em.md` | Any EM composite, Brazil, South Africa, ASEAN, EM FX/bonds analysis |
| `references/asset-playbook.md` | Historical return tables, ERP adjustments, All Weather framework |
| `references/transitions.md` | 14 historical regime transitions with signal-level detail |
