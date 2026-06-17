# FIRE Calculator — Project Description & Assumptions

## Overview

A personal FIRE (Financial Independence, Retire Early) projection tool for a specific user born 1998-08-16 (currently ~27). Single-file vanilla HTML/CSS/JS using Chart.js 4.4.1 from CDN. No build step.

**File:** `fire.html`

---

## User Profile

- **Date of birth:** 1998-08-16
- **Simulation start age:** Computed dynamically from DOB using `Math.round()` — currently 28 (rounds 27.5 up)
- **Simulation end age:** 100
- **No 退職金 (retirement lump sum):** User is not in a job that provides one — omitted
- **Currency:** Japanese yen (¥), values in ¥M (millions) unless noted as ¥K

---

## Simulation Structure — 5 Phases

| Phase | Name | Starts | Ends |
|-------|------|--------|------|
| 1 | Pre-mortgage | Current age (~27) | port_main ≥ house × down% |
| 2 | Mortgage + accumulation | Down payment ready | FIRE condition met |
| 3 | FIRE — early | FIRE age | Age 59 |
| 4 | FIRE + iDeCo unlock | Age 60 | Age 64 |
| 5 | FIRE + iDeCo + nenkin | Age 65 | Age 100 |

### Phase 1 — Pre-mortgage
- No mortgage, no iDeCo, no homeownership costs
- **NISA allocation**: of `savings1` per year, first `min(savings1, ¥3.6M)` goes into `port_main` (NISA until ¥18M lifetime cap, then taxable). Any amount above ¥3.6M/yr goes into a separate cash `downFund` (no investment growth).
- **Two phase-start modes:**
  - **Auto**: Phase 2 starts when `downFund >= house × downPct`
  - **Fixed age**: Phase 2 starts at a user-set age; any shortfall vs. down payment is drawn from `port_main` (NISA); any surplus in `downFund` is invested into `port_main`

### Phase 2 — Mortgage + accumulation
- Mortgage payments begin, iDeCo contributions begin, homeownership running costs begin
- Contains optional **family sub-phase** (see below)
- Down payment is expressed as % of house price (default 20%)

### Phase 3 — FIRE early
- No income, portfolio withdrawal mode
- Healthcare cost bump: **+¥300K/yr** added automatically (switch from 社会保険 to 国民健康保険)
- iDeCo portfolio continues growing (locked, not accessible until 60)

### Phase 4 — FIRE + iDeCo unlock
- iDeCo becomes accessible at age 60 by law (fires regardless of FIRE status)
- User chooses payout mode:
  - **Lump sum (一時金):** port_main += port_ideco at 60; iDeCo = 0
  - **Annuity (年金):** iDeCoAt60 / N added to port_main each year for N years (user sets N, 10–20yr)

### Phase 5 — FIRE + iDeCo + nenkin
- Government pension income (厚生年金 / 国民年金) added from age 65
- User sets annual amount (¥M/yr slider)

---

## Two-Portfolio Model

### port_main — Regular investments (NISA, brokerage, etc.)

**During Phase 1 accumulation:**
```
investThisYear = min(savings1, ¥3.6M)   → port_main (NISA until ¥18M cap, then taxable)
downThisYear   = max(0, savings1 − ¥3.6M) → downFund (cash, no investment return)
port_main = port_main × (1 + realRet) + investThisYear − familyCosts
```

**During Phase 2 accumulation:**
```
port_main = port_main × (1 + realRet) + savings2
          − mortgageCost − housingCosts − familyCosts + 住宅ローン控除
```

**During retirement (phases 3–5):**
```
netWithdrawal = spend + healthcareBump + mortgageCost + housingCosts + familyCosts
              - pensionIncome (if age ≥ 65) - iDeCoPayoutThisYear
port_main = port_main × (1 + realRet) - netWithdrawal + 住宅ローン控除
```

### port_ideco — iDeCo (defined contribution pension)

- Contributions start at Phase 2 (when house is bought), stop at age 60
- Grows at `iDeCoRealRet = iDeCoNominalRet - inflation` every year until 60
- Locked until age 60 (cannot be drawn during phases 1–3)
- At age 60: unlock fires, lump or annuity applied

---

## FIRE Condition

**Not SWR-based.** FIRE age = earliest age from which the portfolio survives to age 100 without `port_main` going negative.

**Detection method:** Binary search (~7 iterations) over candidate FIRE ages. For each candidate, runs a forward simulation from that age to 100. Earliest age where survival = true is the FIRE age.

If FIRE is not achievable by age 99, displays "Not achievable."

---

## Mortgage

### Calculation
Standard annuity formula: `loan × (r(1+r)^n) / ((1+r)^n - 1)` where `r = annualRate/12` and `n = term×12`.

### 住宅ローン控除 (Mortgage tax deduction)
- Applies for `min(13, term)` years on new builds
- Annual deduction = 0.7% of year-end outstanding loan balance
- Capped at ¥210K/yr for general housing
- Uses declining balance (not initial balance): `balance = loan × ((1+r)^n - (1+r)^k) / ((1+r)^n - 1)`
- Deduction added to `port_main` each year during the deduction window

### Down payment
Expressed as **% of house price** (10–30%, default 20%). Phase 1 ends when `port_main >= house × downPct`.

---

## Homeownership Running Costs

Auto-derived from house cost. Start when mortgage begins (Phase 2), permanent thereafter.

| Item | Rate | Basis |
|------|------|-------|
| Fire/earthquake insurance | 0.35% | House cost/yr |
| Repair & maintenance fund | 0.75% | House cost/yr |
| Property tax 固定資産税 | 0.9% | House cost/yr (approx. 1.4% × 65% assessed ratio) |

---

## Family Sub-phase (within Phase 2)

- **First child arrival age:** User-set slider (your age when first child arrives)
- **Number of children:** 0–3 (default 0; 2yr spacing assumed between children)
- **Annual cost per child:** ¥K/yr, simple multiplier
- **Dependency window per child:** From birth until age 18
- Family costs reduce `port_main` growth during the active window
- Family costs continue into retirement phases if children are still dependent

---

## Healthcare Assumption

At FIRE, the user switches from employer 社会保険 to 国民健康保険, adding approximately **¥300K/yr** to annual costs. This is a fixed estimate, not a slider. Applied from FIRE age through the end of the simulation.

---

## iDeCo Assumptions

- Employee (会社員) maximum contribution: ¥23K/month (default)
- Slider range: ¥5K–¥23K/month
- Separate nominal return rate (can match or differ from main portfolio return)
- Contributions eligible from Phase 2 start through age 59 inclusive
- Annuity payout: based on iDeCo balance captured at exactly age 60 (after growth), paid evenly over N years

---

## Inputs Summary

| Slider | Range | Default | Phase |
|--------|-------|---------|-------|
| Starting portfolio (¥M) | 1–20 | 10 | 1 |
| Annual savings pre-mortgage (¥M) | 1–10 | 5 | 1 |
| Investment return nominal (%) | 3–10 | 6 | 1 |
| Inflation (%) | 0–4 | 2 | 1 |
| House purchase timing | Auto / Fixed age toggle | Auto | 2 |
| Target buy age (Fixed mode only) | 28–50 | 32 | 2 |
| House cost (¥M) | 10–50 | 20 | 2 |
| Down payment (% of house) | 10–30 | 20 | 2 |
| Mortgage interest rate (%) | 0.3–3 | 0.7 | 2 |
| Loan term (years) | 5–35 | 35 | 2 |
| Annual savings post-mortgage (¥M) | 0.5–8 | 2 | 2 |
| iDeCo monthly contribution (¥K) | 5–23 | 23 | 2 |
| iDeCo nominal return (%) | 3–10 | 6 | 2 |
| First child arrival age | 28–42 | 32 | 2 |
| Number of children | 0–3 | 0 | 2 |
| Annual cost per child (¥K/yr) | 50–300 | 100 | 2 |
| Annual spend in retirement (¥M) | 2–10 | 4 | 3 |
| iDeCo payout years N (annuity only) | 10–20 | 15 | 4 |
| Pension income (¥M/yr) | 0–3 | 1.2 | 5 |

**Removed from v1:** SWR slider, one-time lump expense slider, FIRE number card (SWR-based target).

---

## Outputs

### Summary cards
- **FIRE age** — earliest survivable retirement age
- **Portfolio at FIRE** — combined port_main + port_ideco at FIRE year
- **Monthly mortgage** — monthly payment + mortgage end age
- **iDeCo at 60** — iDeCo balance at unlock, with payout mode note

### Chart (age START_AGE → 100)
Three lines:
- **Main portfolio** (blue, area fill)
- **iDeCo** (orange, dashed)
- **Combined** (purple, light dashed)

### Annual table
Columns: Age | Phase | Main (¥M) | iDeCo (¥M) | Combined | Costs/yr | Status

Rows shown: all even ages + key ages (FIRE year, mortgage start, mortgage end, age 60, age 65, age 100).

Status badges: FIRE ★, mortgage, pension, iDeCo 解禁, retired.

---

## Technical Notes

- **Real return** = nominal return − inflation (applied to both portfolios)
- **Inflation** adjusts returns only; all values are displayed in real (inflation-adjusted) ¥
- **Portfolio snapshots** are beginning-of-year values (before that year's growth)
- **iDeCo lump sum at 60:** pm reflects the boost immediately in the age-60 row; iDeCo shows ¥0
- **Negative port_main:** allowed during accumulation (cash-flow negative years shown in red in table); causes FIRE detection to push out the FIRE age
- CSS variables pattern supports light/dark theming from the host environment
