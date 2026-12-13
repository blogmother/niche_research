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

## Verify before publishing

The underwriting figures above are drafted defaults, not verified rules. Check each against the primary source before the page goes live: VA Lender's Handbook (M26-7) and 38 CFR 36.4340; USDA HB-1-3555; HUD Handbook 4000.1 and current FHA mortgagee letters; Fannie Mae Selling Guide and Freddie Mac Single-Family Seller/Servicer Guide.
