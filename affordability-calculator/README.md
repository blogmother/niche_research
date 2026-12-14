# How Much Home Can I Afford? (affordability calculator)

Single-file page (`index.html`, no build step) that finds the highest purchase price a buyer qualifies for under VA, USDA, FHA or Conventional rules. Same branding, styling, light/dark toggle and footer as `../blended-mortgage-calculator/` (the theme choice is shared between the two pages).

## Qualifying rule: full note rate

Principal and interest are always calculated at the **full note rate** on the total loan, including any financed upfront MIP, VA funding fee or USDA guarantee fee. A temporary 1-0, 2-1 or 3-2-1 buydown is shown in its own table (yearly payment, subsidy account total) and **never** changes the maximum price.

## Program defaults (editable on the page)

| Program | Housing / total ratio | Min down | Upfront fee | Annual MI |
|---|---|---|---|---|
| VA | none / 41%, plus residual income | 0% | Funding fee: 2.15% first use, 3.3% subsequent (<5% down); 1.5% at 5%+; 1.25% at 10%+; exempt option | none |
| USDA | 29% / 41% | 0% | 1.00% guarantee fee | 0.35% |
| FHA | 31% / 43% | 3.5% | 1.75% UFMIP | 0.55% (LTV >95%) or 0.50%; 0.75% / 0.70% above a $726,200 base loan |
| Conventional | none / 45% | 3% | none | PMI % input, above 80% LTV |

VA residual income uses the Northeast table (Pennsylvania) for loans of $80,000 and above: $450 / $755 / $909 / $1,025 / $1,062 for families of 1–5, plus $80 per additional member, with maintenance and utilities at $0.14 per square foot. Both the 41% ratio and residual income must pass; the page notes when residual income is 20%+ over the table so a higher ratio can be modeled.

## Prefill from a link

Any input id works as a query parameter, plus `prog`:

```
index.html?prog=VA&inc=9000&debt=500&rate=6.5&cash=0&fam=4&vtax=1800
```

## Not modeled

Credit score, reserves, closing costs, seller concessions, county loan limits (unless entered), condo/manufactured-home rules, property eligibility, AUS approvals above the benchmark ratios.

## Verification log

| Figure | Status | Primary source |
|---|---|---|
| FHA UFMIP 1.75%; annual MIP 0.55% (>95% LTV) / 0.50% (≤95%), 0.75% / 0.70% above a $726,200 base loan, terms over 15 years | Verified 2026-12-14. No later premium change found; HUD's FY2026 MMI Fund report (Oct 2026) still cites the 2023 reduction as the latest. | HUD Mortgagee Letter 2023-05, effective for endorsements on or after March 20, 2023 |
| USDA upfront guarantee fee 1.00%, annual fee 0.35% | Verified 2026-12-14 for FY 2027 (Oct 1, 2026 – Sep 30, 2027). Recheck each October. | USDA Rural Development FY 2027 Conditional Commitment Notice, Sept 16, 2026 |
| USDA 29% / 41% ratios | Matches USDA's Jan 2026 SFH Guaranteed program overview; GUS waivers allow 32% / 44% with conditions (effective Nov 4, 2025) | HB-1-3555 Ch. 11 still to be read directly |
| VA funding fee tiers | Verified 2026-12-13 (chart effective April 7, 2023) | va.gov funding fee page |
| VA residual income (Northeast, $80k+), 41% ratio, 20% residual override | Verified 2026-12-13 | 38 CFR 36.4340 |
| FHA 31/43, conventional 45% / 3% min down / 97% LTV, buydown qualifying at note rate | Not yet verified | HUD 4000.1; Fannie Mae Selling Guide B3-6-02, B2-1.3; Freddie Mac Guide |

The page charges FHA annual MIP and the USDA annual fee on the starting loan balance. HUD and USDA compute them on the average outstanding balance for the year, so the page's year-1 figure runs a few dollars high, which makes the max price slightly conservative.

## Verify before publishing

The underwriting figures above are drafted defaults, not verified rules. Check each against the primary source before the page goes live: VA Lender's Handbook (M26-7) and 38 CFR 36.4340; USDA HB-1-3555; HUD Handbook 4000.1 and current FHA mortgagee letters; Fannie Mae Selling Guide and Freddie Mac Single-Family Seller/Servicer Guide.
