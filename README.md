# AI-Based Monitoring, Prediction and Water-Saving Strategies for Data Center Cooling

AI Careers for Women (AICW) Fellowship, Phase 1 project.

A prototype that analyses data center water use, predicts hourly water consumption with machine learning, and tests water-saving strategies such as more recycling and more efficient cooling.

## Data (please read)

| Dataset | Type | File |
|---|---|---|
| India WUE, FY21 to FY25 (yearly) | **Real reported data**, STT GDC India | `INDIA WUE DATA (1).xlsx` |
| Operational data, 30 days of hourly rows (720 rows) | **Simulated data**, not real measurements | `Operational_Data_720_rows (2).xlsx` |

Real yearly WUE fell from 1.34 L/kWh (FY21) to 0.58 L/kWh (FY25), a 56.7% reduction. This is a company-wide yearly figure, while the simulated data represents one facility.

The simulated data was generated with assumed relationships:
- Cooling load = 0.6 × IT energy + 30 × (temperature − 18)
- Water consumption = 0.73 × cooling load (calibrated so the average WUE is about 0.58 L/kWh, the real FY25 value)
- Recycled water = 25% of water consumption; fresh water = the rest
- WUE = water consumption ÷ IT energy (L/kWh)

Cooling load is an illustrative index, not a validated thermal measurement.

## Project files

| File | What it is |
|---|---|
| `INDIA WUE DATA (1).xlsx` | Real yearly WUE data, calculations and trend chart |
| `Operational_Data_720_rows (2).xlsx` | Simulated hourly dataset (720 rows) |
| `water prediction model (1).ipynb` | Python notebook (Google Colab): models and scenarios |
| `water_dashboard.html` | Interactive dashboard (open in a browser; needs internet for the chart library) |

## Project documents

| Document | File |
|---|---|
| Project Synopsis | `AICW_Project_Synopsis.pdf` |
| Project Report | `AICW_Project_Report.pdf` |
| Project Presentation | `AICW_Project_PPT.pptx` |
| Screenshots | `screenshots/` folder |

**Demo video:** https://drive.google.com/file/d/1Gihh-6RXpZHkZGpLwk7bLRTnTsqq68H6/view?usp=drive_link

## Method

1. Inputs: outside temperature, humidity, IT energy, hour of day. Target: water consumption.
2. Date-based split: days 1 to 24 for training, days 25 to 30 for testing (avoids leakage from random splitting of hourly data).
3. Models compared: Linear Regression, Decision Tree, Random Forest.
4. What-if scenarios for water-saving strategies, shown in the notebook and the dashboard.

## Results (test set, days 25 to 30)

| Model | MAE (L) | RMSE (L) | R² |
|---|---|---|---|
| Linear Regression | 0.00 | 0.00 | 1.000 |
| Decision Tree | 11.91 | 16.02 | 0.982 |
| Random Forest | 6.18 | 9.69 | 0.993 |

## Water-saving strategies (what-if scenarios on simulated data)

| Scenario | Fresh water saved |
|---|---|
| Recycle 40% (from 25%) | 20.0% |
| Recycle 50% | 33.3% |
| Cooling 10% more water-efficient | 10.0% |
| Water losses cut by 5% | 5.0% |
| Combined (40% recycling, 10% cooling, 5% losses) | 31.6% |

The percentages are assumptions, not measured results. Recycling cuts fresh water but not total water, so total WUE does not change.

## AI tools used

ChatGPT (early research and planning) and Claude (data checks, code, dashboard and drafts). All outputs were checked against the data. The full list of prompts is in Appendix C of the report.

## Limitations

- The operational data is simulated using linear formulas, so Linear Regression recovers the formula exactly. These scores demonstrate the method and do not prove accuracy on real data centers.
- Outside temperature being the strongest predictor (importance 0.956) is a result of the simulation assumptions, not a real-world finding.
- Recommendations (cooling adjustments, more water recycling, leakage detection) are supported by the prototype only in simulation and need real-world testing.
- The 0.73, 25% and scenario percentages are assumptions, not STT GDC data.

## How to run

Open the notebook in Google Colab, upload `Operational_Data_720_rows (2).xlsx`, and run the cells in order.

