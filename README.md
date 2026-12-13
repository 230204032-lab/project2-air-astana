# Air Astana: Airbus NEO departures stuck in Almaty winter fog

ECO 423 Big Data, Project 2, Task 2. Abdussamat Talgatuly, group 07-N.

**Problem.** On winter evenings, Air Astana flights from Almaty are delayed for hours. This happened on 13 Jan 2026 and 28 Jan 2026, and the airline has warned about it since Nov 2025.

**Bottleneck.** The runway is not the cause, because Almaty is certified to ICAO Cat IIIB. The cause is the take-off of **Airbus NEO aircraft**: Airbus does not let them depart in supercooled fog when visibility is **below 150 m**.

**Data.** The analysis uses 100% real public data: 39,797 METAR weather reports from Almaty airport (UAAA), November to March, winters 2021/22 to 2025/26. They come from the Iowa Environmental Mesonet. No data is simulated, and the files contain no personal data.

## Results

| # | H0 (tested) | Test | Result |
|---|---|---|---|
| 1 | NEO-blocking fog takes the same share of time in the evening (18–24 h) as in the day (10–18 h) | chi-square | **H0 rejected**: evening 2.03% vs day 0.40%, p < 0.001 |
| 2 | Blocked hours per day are the same in Dec–Jan as in Nov, Feb and Mar | Welch t-test | **H0 rejected**: 0.78 h/day vs 0.39 h/day, p = 0.001 |

**Advice.** From December to February, do not plan NEO aircraft on Almaty departures between 18:00 and 10:00 when the forecast shows fog with frost. Plan spare aircraft and crews by the fog forecast.

![result](fig_neo_block.png)

## Files

| File | What it is |
|---|---|
| `memo.pdf` | One-page memo: problem, bottleneck, H1, H0, result, advice |
| `data_note.pdf` | Sources with URLs and download date, cleaning steps, data dictionary, bias check, what the data must not be used for |
| `data_raw.csv` | METAR archive exactly as downloaded: 81,932 rows × 30 columns |
| `data_clean.csv` | Final clean data: 39,797 rows × 22 columns; the target column is `neo_block` |
| `analysis.ipynb` | Cleaning from raw to clean, plus both hypothesis tests, with outputs |
| `fig_neo_block.png` | Chart used in the memo |

## How to re-run

```
pip install pandas scipy matplotlib
jupyter notebook analysis.ipynb   # Run all -> rebuilds data_clean.csv and the tests
```

Source: https://mesonet.agron.iastate.edu/request/download.phtml?network=KZ__ASOS (station UAAA, downloaded 13 Dec 2026).
