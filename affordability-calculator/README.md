# How Much Home Can I Afford? (affordability calculator)

Single-file page (`index.html`, no build step) that finds the highest purchase price a buyer qualifies for under VA, USDA, FHA or Conventional rules. Same branding, styling, light/dark toggle and footer as `../blended-mortgage-calculator/` (the theme choice is shared between the two pages).

## Qualifying rule: full note rate

Principal and interest are always calculated at the **full note rate** on the total loan, including any financed upfront MIP, VA funding fee or USDA guarantee fee. A temporary 1-0, 2-1 or 3-2-1 buydown is shown in its own table (yearly payment, subsidy account total) and **never** changes the maximum price.

## Program defaults (editable on the page)

| Program | Housing / total ratio | Min down | Upfront fee | Annual MI |
|---|---|---|---|---|
| VA | none / 41%, plus residual income | 0% | Funding fee: 2.15% first use, 3.3% subsequent (<5% down); 1.5% at 5%+; 1.25% at 10%+; exempt option | none |
| USDA | 29% / 41% (GUS Accept: no waiver needed; Refer/manual waiver to 32% / 44% at 680+ credit) | 0% | 1.00% guarantee fee | 0.35% |
| FHA | 31% / 43% manual, no compensating factors (37/47 or 40/50 with them; TOTAL Accept not bound by the manual matrix) | 3.5% | 1.75% UFMIP | 0.55% (LTV >95%) or 0.50%; 0.75% / 0.70% above a $726,200 base loan |
| Conventional | none / 45% (Fannie manual ceiling; DU to 50%) | 3% with a first-time buyer or HomeReady, else 5% | none | PMI % input, above 80% LTV |

VA residual income uses the Northeast table (Pennsylvania) for loans of $80,000 and above: $450 / $755 / $909 / $1,025 / $1,062 for families of 1–5, plus $80 per additional member, with maintenance and utilities at $0.14 per square foot. Both the 41% ratio and residual income must pass; the page notes when residual income is 20%+ over the table so a higher ratio can be modeled.

## Prefill from a link

Any input id works as a query parameter, plus `prog`:

```
index.html?prog=VA&inc=9000&debt=500&rate=6.5&cash=0&fam=4&vtax=1800
```

## Not modeled

Credit score, reserves, closing costs, seller concessions, county loan limits (unless entered), condo/manufactured-home rules, property eligibility, HomeReady income limits, and approvals above the manual-underwriting ratios (FHA compensating-factor tiers and TOTAL Accept, USDA GUS Accept and waivers, Fannie DU up to 50%). The page discloses these allowances in each program's note.

## Verification log

| Figure | Status | Primary source |
|---|---|---|
| FHA UFMIP 1.75%; annual MIP 0.55% (>95% LTV) / 0.50% (≤95%), 0.75% / 0.70% above a $726,200 base loan, terms over 15 years | Verified 2026-12-14. No later premium change found; HUD's FY2026 MMI Fund report (Oct 2026) still cites the 2023 reduction as the latest. | HUD Mortgagee Letter 2023-05, effective for endorsements on or after March 20, 2023 |
| USDA upfront guarantee fee 1.00%, annual fee 0.35% | Verified 2026-12-14 for FY 2027 (Oct 1, 2026 – Sep 30, 2027). Recheck each October. | USDA Rural Development FY 2027 Conditional Commitment Notice, Sept 16, 2026 |
| VA funding fee tiers | Verified 2026-12-13 (chart effective April 7, 2023) | va.gov funding fee page |
| VA residual income (Northeast, $80k+), 41% ratio, 20% residual override | Verified 2026-12-13 | 38 CFR 36.4340 |
| USDA 29% PITI / 41% total debt | Verified 2026-12-14. GUS Accept / Accept Full Documentation files need no ratio waiver (11.3.A.1). Refer or manual purchase files may be waived to 32% PITI / 44% TD only if every applicant's validated credit score is 680+ and at least one compensating factor is documented (11.3.A.2). The 29% PITI limit took effect for final GUS submissions on or after Nov 4, 2025 (it had been 34% temporarily). | [HB-1-3555 Ch. 11](https://www.rd.usda.gov/files/3555-1chapter11.pdf), 11.2.A, 11.2.B, 11.3.A, footer "Revised (11-25-25) PN 651"; [PN 651](https://www.rd.usda.gov/media/file/download/pn651.pdf) (Nov 25, 2025) |
| FHA 31% / 43% | Verified 2026-12-14 for manual underwriting. 31/43 is the cap with no compensating factors and the hard cap below a 580 Minimum Decision Credit Score. At 580+: 37/47 with one compensating factor, 40/40 with no discretionary debt, 40/50 with two. Energy Efficient Homes stretch to 33/45. The matrix applies only to manually underwritten loans, so TOTAL Scorecard Accept files are not bound by it. ML 2026-11 rewords the section (terminology only) for case numbers assigned on or after Jan 1, 2027. | HUD Handbook 4000.1, II.A.5.d.viii Approvable Ratio Requirements (Manual), as restated in [Mortgagee Letter 2026-11](https://www.hud.gov/sites/default/files/hudclips/documents/2026-11hsgml.pdf) (Oct 8, 2026) |
| Conventional 45% max DTI (no housing ratio) | Verified 2026-12-14. Manual underwriting: 36% max total DTI, up to 45% if the borrower meets the Eligibility Matrix credit score and reserve requirements. DU: 50% max. No front-end ratio. Note: Lender Letter LL-2026-09 (Nov 4, 2026) revises the manual-underwriting rows of the Eligibility Matrix for loans delivered on or after Feb 22, 2027; it does not change the 36% / 45% DTI caps. | [Fannie Mae Selling Guide B3-6-02](https://selling-guide.fanniemae.com/sel/b3-6-02/debt-income-ratios), Debt-to-Income Ratios (04/02/2025) |
| Conventional 3% min down (97% LTV) | Verified 2026-12-14. Eligibility Matrix footnote (1): "For non-HomeReady purchase transactions without a Community Seconds, at least one borrower must be a first-time home buyer." HomeReady: 97% with no first-time-buyer requirement; qualifying income at or under 80% of AMI. Otherwise 95% (5% down). | [Fannie Mae Eligibility Matrix](https://singlefamily.fanniemae.com/media/20786/display) (Aug 5, 2026), 1-unit FRM purchase, footnote (1); [Selling Guide B5-6-01](https://selling-guide.fanniemae.com/sel/b5-6-01/homeready-mortgage-loan-and-borrower-eligibility) (06/04/2025); B2-1.2-01 (06/01/2022) defers max LTV to the matrix |
| Buydown qualifying at note rate (conventional) | Verified 2026-12-14: "the lender must qualify the borrower based on the note rate without consideration of the bought-down rate." | [Fannie Mae Selling Guide B2-1.4-04](https://selling-guide.fanniemae.com/sel/b2-1.4-04/temporary-interest-rate-buydowns) (08/07/2024) |
| **Unconfirmed** | Not read in primary text this pass: (1) FHA 3.5% minimum required investment at 580+ (4000.1 II.A.2; ML 2026-11 says only "eligible for maximum financing"); (2) FHA, VA and USDA note-rate qualifying with a temporary buydown (the page applies it to every program as a policy choice, which is the conservative reading); (3) whether a manually underwritten conventional loan can reach 97% LTV, since the matrix's manual tables did not extract cleanly; (4) Freddie Mac Guide equivalents (5401.2 DTI, Home Possible / HomeOne 97% LTV). The page models Fannie Mae rules. | Read 4000.1 II.A.2 and the Eligibility Matrix PDF directly; Freddie Mac Single-Family Seller/Servicer Guide |

The page charges FHA annual MIP and the USDA annual fee on the starting loan balance. HUD and USDA compute them on the average outstanding balance for the year, so the page's year-1 figure runs a few dollars high, which makes the max price slightly conservative.

## Verify before publishing

Every default except the items in the **Unconfirmed** row now has a primary-source citation in the log. Re-check them when the sources change (USDA fees each October; Fannie Mae Eligibility Matrix rows change Feb 22, 2027 under LL-2026-09): VA Lender's Handbook (M26-7) and 38 CFR 36.4340; USDA HB-1-3555; HUD Handbook 4000.1 and current FHA mortgagee letters; Fannie Mae Selling Guide and Freddie Mac Single-Family Seller/Servicer Guide.
