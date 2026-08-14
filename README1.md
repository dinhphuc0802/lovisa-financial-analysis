# Financial Variance Analysis — Lovisa Holdings (ASX: LOV)

Analysis of Lovisa's FY2025 results, decomposing revenue growth by region and
assessing whether the company's aggressive store expansion is translating into
productivity gains.

## Business question

Lovisa grew revenue 14.2% in FY2025 but NPAT only 4.7%. Where did the growth come
from, and is the expansion strategy creating or diluting value?

## Data

| Source | Used for |
|---|---|
| Lovisa Annual Report 2025 | Segment revenue, store count by country |
| Worldometer (2025) | Population figures for store density |

**Scope:** FY2024 vs FY2025. Revenue in AUD millions; revenue per store (RPS) in AUD thousands.

**Key assumption:** store counts exclude franchise stores (38 in FY2025) so the
denominator matches company-operated sales revenue.

## Method

1. Build tidy datasets for group results, regional revenue, and store counts
2. Calculate variance and growth rates (absolute and percentage)
3. Derive revenue per store by region as a productivity measure
4. Cross-reference store density against population to test market saturation
5. Test the expansion-dilution hypothesis against all five regions

## Key findings

- **Expansion targets lower-productivity markets.** Europe received 73 net new
  stores — nearly 10x the home market — despite revenue per store (AUD 820k)
  sitting 14% below ANZ (AUD 958k).

- **Growth is concentrated.** Europe and Americas contributed AUD 86.3m of the
  AUD 98.5m total revenue increase (88%), while comparable store sales grew just 1.7%.

- **Two declining regions, two different causes.** ANZ productivity fell 1.3% on
  market saturation (6.58 stores per million people). Europe fell 3.9% on expansion
  pace (+27% store count vs +18% in Americas), with density of only 0.76 per million
  suggesting substantial headroom remains.

- **Expansion does not mechanically dilute productivity.** Americas added 41 stores
  while improving revenue per store 1.5% — a counter-example that rules out the
  simple explanation.

- **Asia demonstrates disciplined pruning.** Store count fell 2.8% while revenue
  per store rose 6.2%, the strongest productivity gain of any region.

## Limitations

Europe's RPS decline may be distorted by opening timing — most new stores opened in
H2 and did not trade a full period. Store density per capita ignores purchasing power
and competitive intensity. The analysis is revenue-based and does not examine regional
profitability, which ultimately determines whether a store is worth opening.

## Tools

Python (pandas, matplotlib), Google Colab

## Skills demonstrated

Financial statement analysis, variance decomposition, KPI design, hypothesis testing
against data, confounder identification, commercial commentary for non-finance stakeholders.

## Files

- `lovisa_variance_analysis_EN.ipynb` — full analysis
- `lovisa_group.csv`, `lovisa_region.csv`, `lovisa_rps.csv` — extracted datasets
