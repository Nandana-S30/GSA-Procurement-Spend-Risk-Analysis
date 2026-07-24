  # GSA Procurement Spend & Risk Analysis

## Dashboard

![Executive Overview](procurement_dashboard_page1.png)
![Vendor Risk Analysis](procurement_dashboard_page2.png)
![Spending Pattern Risk](procurement_dashboard_page3.png)

📄 Full dashboard PDF (all 3 pages): [procurement_dashboard.pdf](procurement_dashboard.pdf)

## Project Objective
To analyze US government (GSA) procurement spending data using Python and Power BI, and find vendors or spending patterns that look statistically unusual — patterns that might be worth a closer look, using the same techniques real auditors use.

## Business Problem
Large organizations process millions of transactions every year. No team can manually check all of them for fraud, invoice splitting, or risky dependence on a single vendor. This project builds a simple way to narrow that down — it doesn't prove anything is wrong, it just points to where a human should look first, the same way a smoke detector doesn't confirm a fire, it just tells you where to check.

## Dataset
- **Source**: USAspending.gov — Award Data Archive (public, official US government data)
- **Agency**: General Services Administration (GSA)
- **Fiscal Year**: FY2023 (Oct 1, 2022 – Sep 30, 2023)
- **Rows analyzed**: 1,353,439 cleaned transactions (from an original 1,561,567)
- A random sample of 300,000 rows is included in this repo due to GitHub's file size limit. All analysis was performed on the full dataset.

## Tech Stack
- **Python (pandas, scipy)** — data cleaning, Benford's Law, statistical testing
- **Power BI** — interactive dashboard

## Methodology
1. **Benford's Law** — In real financial data, the first digit of numbers isn't evenly spread — numbers starting with "1" show up far more often than numbers starting with "9". I checked which vendors' invoice amounts break this expected pattern, using a statistical test (chi-square) to confirm the difference wasn't just random chance.
2. **Threshold-splitting check** — The US government requires extra approval for purchases above $10,000. I checked for vendors with an unusual number of invoices sitting just under that limit, which can be a sign of avoiding oversight.
3. **Vendor concentration check** — I checked whether any department relies too heavily on a single vendor, which is a risk even without any wrongdoing (if that vendor fails, the department has no backup).
4. **Price consistency check** — I checked how much a vendor's pricing varies from their own average, to spot vendors with unusually inconsistent pricing.

## Key Insights

1. **Finding**: One vendor, Booz Allen Hamilton, received $2.6 billion — more than double the next largest vendor (Science Applications International Corp at $1.1 billion).
   **What it means**: GSA's spending is heavily concentrated in a small number of large contractors rather than spread evenly.
   **Recommendation**: Worth reviewing whether this concentration reflects fair competition or limited vendor options in this space.

2. **Finding**: One department, "Federal Acquisition Service," accounts for 84.3% of all GSA spending analyzed.
   **What it means**: Almost all spending activity flows through a single department, which makes sense given its role, but also means any issue there would have an outsized impact.
   **Recommendation**: This department should be the first place any spending audit focuses, simply because of its scale.

3. **Finding**: Using Benford's Law with a statistical significance test, 213 of 313 tested vendors showed patterns that don't match expected natural number distributions.
   **What it means**: This is a high number, and after digging deeper, part of the reason is that vendors selling a narrow range of similar-priced items (like vehicles) naturally don't follow Benford's Law well — this isn't necessarily suspicious. The technique works best as a first filter, not a final answer.
   **Recommendation**: Use this list as a starting point for review, not a conclusion. Vendors should be checked against what they actually sell before treating a flag as meaningful.

4. **Finding**: One vendor, G.T. Machining & Fabricating Ltd., had 11 of its 13 total invoices (85%) sitting just under the $10,000 approval threshold.
   **What it means**: It's very unlikely for the vast majority of a vendor's invoices to land just under an approval limit by chance. This is the strongest individual red flag found in this project.
   **Recommendation**: This vendor's invoices are worth a manual review to understand why so many fall in this narrow range.

5. **Finding**: One vendor, Heritage Interiors LLC, received 44.1% of the entire "Office of Inspector General" department's budget ($2.57M of $5.83M).
   **What it means**: Almost half of this department's yearly spending went to a single company. This could be a normal one-time project (like an office renovation), but it's still a meaningful dependency.
   **Recommendation**: If this is an ongoing relationship rather than a single project, the department should consider bringing in a second vendor to reduce reliance on just one supplier.

6. **Data Quality Alert**: About 13.3% of raw transaction rows were removed during cleaning, mostly due to negative or zero-dollar amounts (likely refunds or corrections) and a small number of duplicate entries.

## How These Results Were Checked
- Used a proper statistical test (chi-square) for Benford's Law instead of just relying on how the numbers "looked"
- Only tested vendors with enough transactions (50+) to make the Benford's Law test meaningful
- Compared raw counts against percentages of each vendor's total activity, since raw counts alone were sometimes misleading (a vendor with many transactions naturally has more near-threshold invoices without it meaning anything)
- Checked and fixed a data issue where very small transaction amounts (like $0.01) were distorting the price consistency numbers
- Tested a possible explanation for the Benford's Law results (narrow product pricing) and reported honestly that it only explained some of the flagged vendors, not all of them
- Confirmed the cleaned dataset's date range and total row counts matched expectations before treating any results as final

## Repository Contents
| File | Description |
|---|---|
| `procurement_analysis.ipynb` | Full Jupyter notebook — cleaning, analysis, and notes on each step |
| `cleaned_procurement_data_sample.csv` | Sample of the cleaned dataset (300,000 of 1,353,439 rows) |
| `benford_results.csv` | Per-vendor Benford's Law results |
| `threshold_splitting_flags.csv` | Vendors flagged for threshold-splitting risk |
| `vendor_concentration_risk.csv` | Departments with high single-vendor dependency |
| `price_volatility.csv` | Vendor pricing consistency results |
| `monthly_spend_trend.csv` | Monthly spend totals |
| `top_vendors_summary.csv` | Top 20 vendors by total spend |
| `department_summary.csv` | Spend totals by department |
| `procurement_analysis.pbix` | Power BI dashboard file |
| `procurement_dashboard.png` | Dashboard screenshot |

## Limitations
This project is meant to demonstrate a detection technique, not serve as a professional audit. A flag from any of these checks means a pattern is statistically unusual — it does not mean something is wrong. There are often legitimate business reasons behind these patterns (like the type of product a vendor sells, or a one-time large project). Any flagged vendor would need a real manual review before drawing conclusions.
