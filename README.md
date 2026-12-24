# sebi-capital-market-activity-tracker
Python analysis of SEBI primary market issuance in India, FY2024-25 vs FY2025-26: IPO+FPO, rights, preferential allotments and QIPs. MBA Applied Finance 2026, Group 7.
# SEBI Capital Market Activity Tracker (Group 7)

**MBA Applied Finance 2026 | Chitkara Business School | Track 9**

A basic Python analysis of primary market issuance in India, comparing FY2024-25 with FY2025-26.

📓 **[Open the notebook in Google Colab](https://colab.research.google.com/drive/1bOtwgGglDV-BEmSOzRfG2QZn9fQeR1PQ)**

## Objective

1. Measure how the number of issues and the amount raised changed in each segment.
2. Identify the segment with the largest percentage change in amount.
3. Check whether issue count and amount moved in different directions.
4. Check whether the two years are comparable (units and sources).
5. Identify the data needed to explain the changes.

## Data used

Source: SEBI primary market issuance data. Amounts are in ₹ crore (assumed from the column names); issues are counts.

| File | Contents |
|---|---|
| `sebi_primary_market_fy25_fy26.csv` | Both years combined (main input) |
| `sebi_fy2024_25.csv` | FY2024-25 only (used for cross-checking) |
| `sebi_fy2025_26.csv` | FY2025-26 only (used for cross-checking) |

Segments: public equity (IPO+FPO), rights issues, preferential allotments, QIPs, debt public issues and debt private placement.

## Methodology

**Tools:** Python (pandas, NumPy, Matplotlib, Seaborn) in Google Colab.

1. **Load** the data as text to preserve raw values.
2. **Assess quality:** missing values, "not found" entries, duplicate categories, and agreement between the single-year and combined files.
3. **Clean:** convert text to numbers. "not found" is left blank; nothing is estimated or deleted.
4. **Log** data issues in `correction_log.csv`.
5. **Analyse:** percentage change in amount and issue count, and average amount per issue. Equity segments are compared together; debt is treated separately.
6. **Verify** equity totals against a hand calculation using `assert`.

## Findings

| Equity segment | FY2024-25 (₹ crore) | FY2025-26 (₹ crore) | Change |
|---|---:|---:|---:|
| Public equity (IPO+FPO) | 1,90,477.96 | 1,88,704.92 | -0.93% |
| Rights issues | 19,711.57 | 46,168.00 | +134.22% |
| Preferential allotments | 84,083.86 | 1,48,219.15 | +76.28% |
| QIPs | 1,35,596.94 | 67,853.51 | -49.96% |
| **Total equity** | **4,29,870.33** | **4,50,945.58** | **+4.90%** |

- Total equity raised rose about 4.9%, but the change was uneven across segments.
- Rights issues had the largest percentage increase, while preferential allotments added the most in rupee terms.
- QIP fundraising roughly halved.
- Public equity amount was nearly flat even though the number of issues rose.

These figures show what changed, not why.

## Dashboard

### Amount raised by equity segment
![Equity amount raised by segment](images/chart1_amount_raised.png)

### Percentage change in amount
![Change in amount raised](images/chart2_amount_change.png)

## Limitations

- Only two years of annual totals, which is not enough to establish a trend.
- Traded turnover data is not included, so turnover questions cannot be answered.
- The FY2024-25 debt public issues figure is missing.
- The FY2025-26 rights issue amount is 4.53 crore above the value implied by the source note.
- The ₹ crore unit is assumed and needs confirmation against the source.
- Issue counts are not company counts.

**Next steps:** add monthly data, turnover, the missing debt figure and confirmation of units.

## Disclaimer

This is an academic research note, not investment advice.
