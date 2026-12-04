# Istanbul Transit Analytics

**Temporal and spatial dynamics of public transit demand in Istanbul**, using 96 M hourly passenger records (March–October 2024).

[![Paper](https://img.shields.io/badge/IEEE%20ICHORA%202026-10.1109%2FICHORA69329.2026.11537204-00629B)](https://doi.org/10.1109/ICHORA69329.2026.11537204)
![Python](https://img.shields.io/badge/Python-3.x-3776AB?logo=python&logoColor=white)
![scikit-learn](https://img.shields.io/badge/scikit--learn-F7931E?logo=scikitlearn&logoColor=white)
![statsmodels](https://img.shields.io/badge/statsmodels-SARIMA-4B8BBE)
![Data](https://img.shields.io/badge/data-IMM%20Open%20Data%20(CC%20BY%204.0)-lightgrey)

This is the code for the paper *"Temporal and Spatial Dynamics of Public Transit in Istanbul: A Data-Driven Analysis of Passenger Demand Patterns"* (IEEE ICHORA 2026). It covers the full pipeline, from 96 M raw records to an analysis-ready dataset, and then four complementary views of demand: classification, regression, forecasting and clustering.

## Research questions

| | Question | Approach |
|---|---|---|
| **RQ1** | Can passenger demand levels be classified from temporal and categorical transit features? | 3-class classification with mode-specific thresholds |
| **RQ2** | Which models work best for volume prediction and short-term forecasting? | Regression on time-window aggregates + daily SARIMA |
| **RQ3** | Do natural temporal demand regimes exist that can inform capacity planning? | K-Means on a 7 day × 8 time-window demand matrix |

## Key results (as reported in the paper)

| Task | Best model | Result |
|---|---|---|
| Demand-level classification (Low / Medium / High) | Random Forest | **81.14 %** accuracy (random baseline 33.3 %) |
| Aggregate volume regression | Random Forest | **R² = 0.9669**, MAPE 18.72 %, WMAPE 11.66 % |
| Daily system-wide forecasting | SARIMA(2,1,3)(0,1,2)₇ | **MAPE 5.83 %** |
| Temporal demand regimes | K-Means, K = 5 | Hopkins statistic 0.817 |

<details>
<summary>Full model comparison</summary>

**Classification**: 500 K stratified sample, 80/20 split, ~150 features after one-hot encoding

| Model | Accuracy | F1 |
|---|---|---|
| Random Forest | 81.14 % | 0.81 |
| MLP (512-256-128-64) | 81.04 % | 0.81 |
| Decision Tree | 75.52 % | 0.76 |
| AdaBoost (100 × depth-5 trees, SAMME) | 61.72 % | 0.62 |

**Regression**: 141,502 aggregated records (≥ 500 passengers), 80/20 split

| Model | R² | RMSE | MAPE | WMAPE |
|---|---|---|---|---|
| Random Forest | 0.9669 | 4,611 | 18.72 % | 11.66 % |
| MLP (128-64-32) | 0.9059 | 7,780 | 23.92 % | 17.93 % |

</details>

### Main findings

- **Bagging beats boosting on noisy transit data.** Random Forest was the best model for both classification and regression. AdaBoost's sequential reweighting amplifies label noise and stays below the 70 % threshold.
- **Temporal features decide demand *level*, spatial features decide demand *volume*.** For classification, the most important features were time window, cyclical hour encoding and peak flags. For regression, they were transit line (48.2 %), transport mode (15.7 %) and time window (12.6 %).
- **Matching the prediction granularity to planning decisions matters.** Aggregating to (date, time window, mode, line) took regression MAPE from above 100 % on raw records to below 20 %.
- **Five demand regimes:** weekday peak, weekend/midday leisure, early-morning transition (06–08), weekday night and weekend night. Weekend nights carry 85 % more demand than weekday nights. Metro holds a 44–48 % share in every regime.

## Data

The data is the [Hourly Public Transport Data Set](https://data.ibb.gov.tr/dataset/hourly-public-transport-data-set) from the Istanbul Metropolitan Municipality (IMM) Open Data Portal, licensed under CC BY 4.0.

| | |
|---|---|
| Records | 96,478,163 |
| Period | 2024-03-01 → 2024-10-18 |
| Attributes | 13 (date, hour, transport/road type, line, fare type, transaction type, district, station, passages, passengers) |
| Passengers | 1,136,226,293 |
| Lines / stations | 951 / 434 |

**Preprocessing** (`preprocessing.ipynb`):

1. Derive the transport mode from line names (Metro, Metrobus, Marmaray, Tram, Funicular, Cable Car, Ferry, Bus). For Bus, keep only the top 10 lines.
2. Remove exact duplicates (19.46 %).
3. Impute hierarchically: line mode, then transport-mode mode.
4. Keep outliers as IQR / z-score indicator flags.
5. Aggregate into **8 domain-driven time windows** (0–5, 6, 7–8, 9–11, 12–14, 15–17, 18–19, 20–23 h).

The result is a dataset reduced by more than 90 %, with 99.8 % completeness.

The data files are stored with **Git LFS** (`data/raw/*.zip`, `data/processed/*.zip`, about 1.7 GB in total).

## Repository structure

| Notebook | Purpose |
|---|---|
| `dataset_desc_raw.ipynb` | Combine monthly CSVs, run the dataset overview and quality assessment |
| `primaryEda.ipynb` | Integration, duplicate analysis, initial aggregation |
| `detailedEDA.ipynb` | Temporal, modal and spatial demand profiles |
| `preprocessing.ipynb` | Cleaning, imputation, outlier flags, time-window engineering |
| `classification.ipynb` | RQ1: DT / RF / MLP / AdaBoost demand-level classification |
| `regression.ipynb` | RQ2: RF / MLP volume regression |
| `time_series.ipynb` | RQ2: SARIMA grid search, system-wide and per-mode forecasts |
| `clustering.ipynb` | RQ3: Hopkins test, elbow/silhouette, K-Means regimes |
| `association_mining.ipynb` | Exploratory Apriori rules (fare type × mode × demand level); not part of the paper |
| `test/` | Exploratory experiments (alternative classifiers/regressors, ensemble and clustering variants) |

## Quick start

```bash
git lfs install
git clone https://github.com/EdizArkin/istanbul-transit-analytics-ai.git
cd istanbul-transit-analytics-ai
pip install -r requirements.txt

# unpack the data (the notebooks read from data/local/ and data/processed/)
unzip data/raw/hourly_transportation_2024.zip -d data/local/
unzip data/processed/preprocessed_transport_data.zip -d data/processed/
jupyter notebook
```

If you only want to run the models, start from `classification.ipynb`, `regression.ipynb`, `time_series.ipynb` or `clustering.ipynb`. They read `data/processed/preprocessed_transport_data.csv`.

> Headline numbers in this README are the values reported in the paper. Re-running the notebooks can give different outputs for some steps.

## Citation

```bibtex
@inproceedings{tur2026istanbul,
  title     = {Temporal and Spatial Dynamics of Public Transit in Istanbul: A Data-Driven Analysis of Passenger Demand Patterns},
  author    = {Tur, Beyaz{\i}t and Kobak, Ediz Ark{\i}n and Ko{\u{g}}u{\c{s}}, Mert and Demir, Alper},
  booktitle = {2026 8th International Congress on Human-Computer Interaction, Optimization and Robotic Applications (ICHORA)},
  year      = {2026},
  publisher = {IEEE},
  doi       = {10.1109/ICHORA69329.2026.11537204}
}
```

## Authors

Beyazıt Tur, Ediz Arkın Kobak, Mert Koğuş, and Alper Demir, Department of Computer Engineering, İzmir University of Economics.

## License

The code is released under the [MIT License](LICENSE). The data belongs to IMM and is used under CC BY 4.0.