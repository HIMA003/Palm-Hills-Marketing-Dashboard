# Palm-Hills-Marketing-Dashboard
# Palm Hills Marketing Campaign Analysis, 2023 to 2025

## 1. Executive summary

- **Spend grew fast, leads fell.** Campaign spend rose from EGP 2.33 bn in 2023 to EGP 4.09 bn in 2025 (+75%), while the number of leads dropped from 5.18 M to 3.90 M (-25%).
- **Cost per lead more than doubled.** CPL went from EGP 450 (2023) to EGP 707 (2024) and EGP 1,049 (2025). This is the most important finding in the dataset.
- **Units sold grew.** Units sold rose from 79,858 to 139,130 (+74%), so cost per unit sold stayed roughly flat at about EGP 27k to 29k. Growth in sales is tracking growth in spend, but the lead engine behind it is getting weaker.
- **Platform, area, property type and campaign type make almost no difference.** CPL, CTR and cost per unit are nearly identical across all of them. Either the data was allocated evenly, or the channel mix is not where performance is decided. Budget reallocation decisions should not be based on this split alone.
- **Revenue and profit need validation.** Revenue computed as units sold times average unit price comes to EGP 2.73 trillion against EGP 9.8 bn of spend, which is implausible for marketing data. Treat the revenue and profit figures as provisional until the definition is confirmed (see Section 5).

## 2. Data and method

- **Source:** `Palm_Hills_Marketing_Dataset_2023_2025.xlsx`, one sheet, 12,000 campaign rows, 15 columns.
- **Grain:** one row per campaign (`Campaign_ID`), with year, project, area, property type, platform, campaign type, funnel metrics (reach, clicks, leads, site visits, units sold), cost and average unit price.
- **Quality checks** (run in `analysis/kpi_analysis.py`):
  - No missing values, no duplicate rows, no duplicate IDs.
  - Funnel order holds on every row: leads never exceed clicks, site visits never exceed leads, units sold never exceed site visits.
- **KPI definitions used here:**
  - CPL = total campaign cost / total leads
  - CTR = total clicks / total reach
  - Cost per unit = total campaign cost / total units sold
  - Lead-to-unit rate = units sold / leads
  - Revenue (assumed) = units sold x average unit price
  - Profit (assumed) = revenue - campaign cost

Aggregates are computed from sums, not averages of row-level ratios, so large campaigns are weighted correctly.

## 3. Key insights

### 3.1 Efficiency is deteriorating year on year

| Year | Campaigns | Spend (EGP bn) | Leads | Units sold | CPL (EGP) | Cost per unit (EGP) | Lead-to-unit |
|------|-----------|----------------|-------|------------|-----------|---------------------|--------------|
| 2023 | 3,642 | 2.33 | 5,182,160 | 79,858 | 450 | 29,195 | 1.54% |
| 2024 | 4,242 | 3.40 | 4,808,203 | 124,620 | 707 | 27,288 | 2.59% |
| 2025 | 4,116 | 4.09 | 3,897,730 | 139,130 | 1,049 | 29,391 | 3.57% |

![Spend and CPL by year](figures/01_spend_vs_cpl_by_year.png)

Lead-to-unit conversion more than doubled, from 1.54% to 3.57%. Part of the rise in cost per lead is therefore offset by better lead quality or sales follow-up. Leads are the upper-funnel volume, and that volume is shrinking.

Campaign-level spend and leads are slightly negatively correlated (r = -0.17). Spending more on a single campaign does not reliably buy more leads.

### 3.2 Channel, area, and property type are almost identical

| Dimension | Range of CPL (EGP) | Range of CTR | Range of cost per unit (EGP) |
|-----------|--------------------|--------------|------------------------------|
| Platform (4) | 703 to 718 (2%) | 4.49% to 4.51% | 28.4k to 28.9k |
| Area (4) | 679 to 718 (6%) | 4.48% to 4.51% | 27.1k to 29.0k |
| Property type (3) | 695 to 716 (3%) | 4.49% to 4.51% | 28.2k to 28.9k |
| Campaign type (3) | 699 to 714 (2%) | 4.48% to 4.51% | 28.3k to 28.9k |

![CPL by platform and area](figures/02_cpl_by_platform_area.png)

Instagram, Google, Facebook and YouTube each received roughly a quarter of the budget and returned nearly the same results. Project-level CPL is also tightly grouped, from EGP 679 (Palm Hills New Capital) to EGP 725 (The Crown). Area-level differences are the widest, with New Capital cheapest per lead and West Cairo most expensive, but the gap is small.

This is the main limitation of the dataset. In real campaign data, channels and audiences usually differ a lot. Here they do not, which suggests either synthetic or evenly allocated data, or that the campaign table does not capture what actually drives performance. Confirm the data source before drawing conclusions about channels.

### 3.3 Funnel shape

![Funnel totals](figures/03_funnel_totals.png)

Across the full period the funnel reads: 3.87 bn reach, 174 M clicks, 13.9 M leads, 4.86 M site visits and 343,608 units sold. The click-to-lead rate is about 8%, and the lead-to-unit rate is about 2.5% overall. Most of the drop-off happens between leads and site visits.

## 4. Recommendations

1. **Diagnose the CPL increase before adding budget.** Cost rose 75% while leads fell 25%. Check whether the increase came from higher bids, audience saturation, weaker creative, or changes in lead definition. Start with 2024 to 2025 campaign-level data.
2. **Stop using channel and area splits as the main allocation signal.** Until the data shows real differences, test budget shifts with controlled experiments, such as holding out a region or platform for a set period.
3. **Add lead-quality tracking.** Track the share of leads that reach site visits and sales by campaign and channel. Current volume-based KPIs hide quality differences.
4. **Fix the revenue definition** (see Section 5) before presenting revenue or profit to stakeholders.
5. **Set a target CPL and a ceiling** based on 2023 performance (EGP ~450) and the margin per unit sold, then pause campaigns that stay above that ceiling for several weeks.

## 5. Data caveats

- **Revenue and profit are assumptions.** Units sold x average unit price gives EGP 2.73 trillion of revenue against EGP 9.8 bn of spend, which is not believable for marketing data. Likely cause: `Avg_Unit_Price` is a project-level list price rather than the price of units actually sold in each campaign. Confirm the definition before publishing revenue or profit figures.
- **Currency is not stated in the file.** EGP is assumed because the project is in Egypt.
- **Spend per campaign is small** (average EGP 818k) relative to the unit prices in the file. Confirm whether `Campaign_Cost` covers the full media budget or only part of it.
- **The `.pbix` data model could not be fully read outside Power BI.** Dashboard numbers were recomputed from the Excel file. Check that the model's table row count and totals match the Excel source.
- **Year 2025 may be partial** depending on the extract date. Confirm before comparing full years.

## 6. Next steps

- Confirm definitions for revenue and campaign cost with the source team, then update the DAX measures.
- Add a "CPL vs target" card and a lead-quality page to the dashboard.
- Re-run `analysis/kpi_analysis.py` after each data refresh to keep figures and the report in sync.
