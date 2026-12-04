# FIR Time Series Analysis & Forecasting

A Jupyter notebook that turns daily E-FIR (electronic First Information Report) counts into weekly district totals, then forecasts them with **pandas** and **statsmodels**. Cleaning and exploration cover every district; the forecasting section works through one of them, Central.

[![Python](https://img.shields.io/badge/python-3.13-blue.svg)](https://www.python.org/)
[![pandas](https://img.shields.io/badge/pandas-3.x-150458.svg)](https://pandas.pydata.org/)
[![statsmodels](https://img.shields.io/badge/statsmodels-0.14-green.svg)](https://www.statsmodels.org/)
[![scikit-learn](https://img.shields.io/badge/scikit--learn-metrics-F7931E.svg)](https://scikit-learn.org/)
[![Jupyter](https://img.shields.io/badge/Jupyter-Notebook-F37626.svg)](https://jupyter.org/)

> **Note:** This repository contains code only. The FIR dataset and the notebook's outputs are not included, so you need your own data file to run it. See [Data Format](#data-format).

---

## Table of Contents

- [Workflow](#workflow)
- [Models & Evaluation](#models--evaluation)
- [Project Structure](#project-structure)
- [Data Format](#data-format)
- [Getting Started](#getting-started)
- [Forecasting Another District](#forecasting-another-district)
- [Known Limitations](#known-limitations)
- [Upcoming Roadmap](#upcoming-roadmap)
- [Contributing](#contributing)
- [Author](#author)

---

## Workflow

```mermaid
flowchart TD
    subgraph Prep["1. Data Preparation (all districts)"]
        Raw["Daily E-FIR records"] --> Checks["Check missing values, duplicates and dates"]
        Checks --> Daily["Daily totals per district"]
        Daily --> Weekly["Weekly totals (Monday to Sunday)"]
        Weekly --> Complete["Keep weeks with all 7 days"]
    end

    subgraph Explore["2. Exploration"]
        Complete --> Stats["District comparison: mean, spread, variability"]
        Complete --> Central["Central district series"]
        Central --> Tests["Rolling mean, ADF test, ACF, PACF, seasonal lags"]
    end

    subgraph Forecast["3. Forecasting (Central district)"]
        Tests --> Models["Baselines, AR(1) and ARIMA"]
        Models --> Eval["Holdout test and walk-forward validation"]
        Models --> Future["AR(1) 4-week forecast with 95% interval"]
    end
```

---

## Models & Evaluation

| Model | Role |
| :--- | :--- |
| Mean | Baseline: the average of past weeks |
| Naive | Baseline: the most recent week's value |
| AR(1) | Main model, also used for the 4-week forecast |
| ARIMA (1,0,0), (2,0,0), (1,0,1), (2,0,1) | Alternatives, also compared on AIC and BIC |

Forecasts are scored with MAE and RMSE in two ways:

- **Holdout test**: train on the earlier weeks and forecast the final 12 in one go. All models are scored this way.
- **Walk-forward validation**: forecast one week ahead, add the actual value, refit and repeat. This covers the two baselines and AR(1).

AR(1) residuals are checked with a residual plot, their ACF and the Ljung-Box test.

---

## Project Structure

```text
FIR-time-series-analysis/
├── Districtwise_FIR_predict.ipynb   # Full analysis, from raw data to forecast
├── requirements.txt                 # Python dependencies
├── Readme.md                        # Project documentation
└── E_FIR.xlsx                       # Your data file (git-ignored, not included)
```

---

## Data Format

The notebook reads the first sheet of `E_FIR.xlsx`, which needs these columns:

| Column | Type | Description |
| :--- | :--- | :--- |
| `Range` | text | Police range the district belongs to |
| `District` | text | District name |
| `Date` | date | Date of the record |
| `Crime_Head` | text | Crime category |
| `E_FIR` | integer | Number of E-FIRs |

The forecasting section expects a district named `Central` with more than 60 complete weeks of data.

---

## Getting Started

### 1. Clone the Repository

```bash
git clone https://github.com/Navamanidhassan/FIR-time-series-analysis.git
cd FIR-time-series-analysis
```

### 2. Create a Virtual Environment

```bash
# On Windows:
python -m venv .venv
.venv\Scripts\activate

# On macOS/Linux:
python3 -m venv .venv
source .venv/bin/activate
```

### 3. Install Dependencies

```bash
pip install -r requirements.txt "statsmodels<0.15" notebook
```

> **Note:** Keep `statsmodels` below 0.15. With 0.15.0, the AR(1) and ARIMA holdout forecasts fail with `No supported index is available`.

### 4. Add Your Data and Run

Place `E_FIR.xlsx` in the project folder, then open the notebook and run the cells from top to bottom:

```bash
jupyter notebook Districtwise_FIR_predict.ipynb
```

---

## Forecasting Another District

Replace `'Central'` with another district name in the two cells that select the series:

```python
central = (
    weekly_complete[
        weekly_complete['District'] == 'Central'
    ]
    ...
)

central_full = (
    weekly_complete[weekly_complete['District'] == 'Central']
    ...
)
```

Chart titles also say "Central District", so update those too.

---

## Known Limitations

- **Repeated records are added together.** Rows with the same district, date and crime head are summed. If they are duplicate entries rather than separate counts, totals will be too high.
- **Dropped weeks leave gaps.** Incomplete weeks are removed, and the models treat the weeks on either side as consecutive.
- **No seasonal model.** Seasonal lags are explored, but none of the models include a seasonal term.

---

## Upcoming Roadmap

- [ ] Add bias (mean error) to the walk-forward results.
- [ ] Include the ARIMA models in walk-forward validation and choose a final model.
- [ ] Extend forecasting from Central to the other districts.

---

## Contributing

Contributions are welcome, from typo fixes to new forecasting models.

1. **Fork** the repository.
2. **Create** your feature branch: `git checkout -b feature/AmazingFeature`
3. **Commit** your changes: `git commit -m "feat: Add amazing new feature"`
4. **Push** to the branch: `git push origin feature/AmazingFeature`
5. **Open** a Pull Request.

Have a suggestion or found a bug? Open an [Issue](https://github.com/Navamanidhassan/FIR-time-series-analysis/issues).

---

## Author

**Navamanidhassan**
- GitHub: [@Navamanidhassan](https://github.com/Navamanidhassan)
- Repository: [FIR-time-series-analysis](https://github.com/Navamanidhassan/FIR-time-series-analysis)
