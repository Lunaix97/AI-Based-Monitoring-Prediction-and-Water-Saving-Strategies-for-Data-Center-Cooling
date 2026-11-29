# AI-Based Monitoring, Prediction and Water-Saving Strategies for Data Center Cooling

A prototype that analyses data center water use, predicts hourly water consumption with machine learning, and shows how recycled water reduces freshwater demand.

## Data (please read)

| Dataset | Type | File |
|---|---|---|
| India WUE, FY21 to FY25 (yearly) | **Real reported data**, STT GDC India ESG report | `INDIA WUE DATA (1).xlsx` |
| Operational data, 30 days of hourly rows (720 rows) | **Simulated data**, not real measurements | `Operational_Data_720_rows (2).xlsx` |

The simulated data was generated with assumed relationships:
- Cooling load = 0.6 × IT energy + 30 × (temperature − 18)
- Water consumption = 0.73 × cooling load (calibrated so the average WUE is about 0.58 L/kWh, the real FY25 value)
- Recycled water = 25% of water consumption; fresh water = the rest
- WUE = water consumption ÷ IT energy (L/kWh)

Cooling load is an illustrative index, not a validated thermal measurement.

## Files

- `INDIA WUE DATA (1).xlsx`: real yearly WUE data and trend chart (1.34 in FY21 to 0.58 in FY25, about 56.7% lower).
- `Operational_Data_720_rows (2).xlsx`: simulated hourly dataset.
- `water prediction model (1).ipynb`: machine-learning notebook (Python, Google Colab).
- `water_dashboard.html`: interactive dashboard (open in a browser; needs internet to load the chart library).

## Method

1. Inputs: outside temperature, humidity, IT energy, hour of day. Target: water consumption.
2. Chronological split: days 1 to 24 for training, days 25 to 30 for testing (avoids leakage from random splitting of hourly data).
3. Models compared: Linear Regression, Decision Tree, Random Forest.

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

## Limitations

- The operational data is simulated using linear formulas, so Linear Regression recovers the formula exactly. These scores demonstrate the method and do not prove accuracy on real data centers.
- Outside temperature being the strongest predictor (importance 0.956) is a result of the simulation assumptions, not a real-world finding.
- Recommendations (cooling adjustments, more water recycling, leakage detection) are supported by the prototype only in simulation and need real-world testing.
- The 0.73 and 25% values are assumptions, not STT GDC data.

## How to run

Open the notebook in Google Colab, upload `Operational_Data_720_rows (2).xlsx`, and run the cells in order.
