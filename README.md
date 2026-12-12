# Delhi Air Quality Analysis (2021–2024): When, Where and How Bad?

A business-analyst style study of **4 years of daily air-quality readings from 3 Delhi monitoring stations (NSUT, ITO, "Station 3")**. The goal is to answer the questions an operations or policy team would ask: *when* should we act, *where* is the problem worst, and *which levers are worth pulling?*

**Tools:** Python (pandas, NumPy, Matplotlib, Seaborn, SciPy), Jupyter

## Key findings

| # | Finding | Evidence |
|---|---|---|
| 1 | Air is **Poor or worse (AQI > 200) on 49%** of station-days; only ~2% of days are truly "Good" | 4,383 station-days |
| 2 | Pollution is **seasonal and repeats every year**: Nov (353), Dec (311), Jan (309) are **3.6x** the monsoon level (~98) | Monthly averages, month × year heatmap |
| 3 | **88% of Severe days (AQI > 400) fall in Nov–Jan**; the Very Poor season starts around **15–31 October** | 132 severe days |
| 4 | Summer (Mar–Jun) is also bad: **48%** of days are Poor or worse | Season table |
| 5 | **PM2.5 / PM10 dominate the AQI** (correlation 0.83–0.92) | Correlation analysis |
| 6 | **ITO has a traffic-type signature** (NO2 1.9x, CO 1.5x NSUT); NSUT and Station 3 a **dust-type signature** (PM10 1.3–1.4x ITO) | Pollutant profile |
| 7 | **Sundays/holidays are not cleaner** (209.6 vs 209.9, Mann-Whitney p = 0.90): day-based traffic rules alone are unlikely to help | Hypothesis tests |
| 8 | Stations **disagree on 28% of days**, so alerts should use more than one station | Station agreement |
| 9 | A 20% cut in Nov–Jan pollution still leaves ~82% of those days Poor or worse; a **40–50% cut** is needed to change the picture | What-if scenario |
| 10 | Modest improvement 2021 → 2024: average AQI **-7%**, Very Poor days **93 → 66** | Yearly trend |

![Monthly AQI](images/02_monthly_aqi.png)
![Month-year heatmap](images/03_month_year_heatmap.png)

## Recommendations

1. Have the **peak-season plan ready by early October** (staff, inspections, advisories, hospital capacity).
2. Add a **dust-control plan for March–June** and use the monsoon for maintenance and infrastructure work.
3. Focus monitoring and control budgets on **particulate matter (PM2.5/PM10)**.
4. Match the measure to the area: **traffic measures** for central junctions like ITO, **dust control** elsewhere.
5. Do not rely on **day-based traffic restrictions** alone; test them before scaling up.
6. Use **multi-station alert rules** plus local advisories.
7. Set realistic targets: smaller cuts reduce *Very Poor* days first, not "clean air".

## What I did

1. **Cleaning:** combined 3 files, verified a gap-free calendar and weekday coding, found that the holiday flag includes **every Sunday**, fixed 3 impossible PM2.5 sensor readings (a value of 1000 and two of 0.05), documented other anomalies instead of deleting real extremes.
2. **Analysis:** key numbers, AQI categories (CPCB bands), seasonality, year-over-year trend, station comparison, pollutant correlation, hypothesis tests (Mann-Whitney U, Kruskal-Wallis), severe-episode timing, station agreement, what-if scenario.

## Limitations

- Only 4 years of data and **no weather data**, so policy effects cannot be separated from weather.
- **No source data** (traffic counts, construction, stubble burning): "traffic" and "dust" are interpretations of the pollutant pattern, not proven causes.
- The third data file had no station name, so it is labelled "Station 3".
- The AQI is given, not recalculated; the "city average" is a simple mean of 3 stations.
- `Holidays_Count` includes every Sunday, so it means "Sunday or public holiday".
- Some days have PM2.5 > PM10 (66 at ITO, mostly late 2021), which suggests measurement noise.

## Project structure

```
delhi-air-quality-analysis/
├── README.md
├── requirements.txt
├── data/
│   ├── raw/                  # the 3 original station files
│   └── air_quality_clean.csv # cleaned, combined data (created by the notebook)
├── images/                   # charts saved by the notebook
└── notebooks/
    └── delhi_air_quality_analysis.ipynb
```

## How to run

```bash
pip install -r requirements.txt
cd notebooks
jupyter notebook delhi_air_quality_analysis.ipynb   # Run all cells
```

The notebook must be run from the `notebooks/` folder (it uses paths like `../data/raw/`).
