# ISE 518 Group 6: Bearing RUL Prediction and Maintenance Decision Support

[![Open In Colab](https://colab.research.google.com/assets/colab-badge.svg)](https://colab.research.google.com/github/ise518kfupmer/ISE518-Group6-Bearing-RUL/blob/main/ISE518%20Final%20Project%20Group6.ipynb)

**Course:** ISE 518 Data Analytics for Reliability and Maintenance, KFUPM (Dr. Alaa Khamis)

**Team:** Abdulaziz Alsaqer, Abdulkarim Musse, Ali Alabdrabareda, Mohammed Almatowa

## Final Project Notebook
`ISE518 Final Project Group6.ipynb` contains the complete project:
1. Problem characterization
2. Literature review
3. Data loading from a public URL
4. Data exploration and preparation
5. Evaluation protocol without data leakage
6. Random Forest RUL model with parameter experiments
7. Comparative approaches, each tuned with its own grid of settings (Gaussian process, XGBoost, KNN, decision tree, linear regression, exponential degradation model, classifiers and statistical forecasting)
8. Evaluation and results
9. Prescriptive analytics (acceleration factor, optimal replacement age, a PuLP schedule and a scenario analysis that selects the best decision for each duty and cost ratio)
10. Project dashboard and a live monitoring replay with OpenTelemetry
11. Engineering interpretation and recommendations
12. Summary
13. AI use and reflection
14. References

## How to Run
1. Click **Open in Colab** above.
2. Select `Runtime > Run all`. The notebook finishes in about 2 to 3 minutes.
3. The first code cell installs `pulp<3` (and `xgboost` and `opentelemetry-sdk` if they are missing) automatically.
4. The data are read directly from public URLs. No download, upload, Google Drive or credentials are needed.

## Data
* **Original dataset:** KAIST Ball Bearing Vibration and Temperature Run-to-Failure Dataset, Mendeley Data v6, DOI [10.17632/5hcdd3tdvb.6](https://data.mendeley.com/datasets/5hcdd3tdvb/6), CC BY 4.0 (129 hourly CSV files, about 4.3 GB).
* **Processed files:** `data/kaist_hourly_features.parquet` and `data/kaist_raw_hour0.parquet` are produced from the original files by the loading code in Section 3 of the notebook. They are read by default (`DATA_SOURCE = 'github'`) to keep the run time short.
* **Full rebuild:** set `DATA_SOURCE = 'url'` in Section 3.2 to rebuild everything from the original Mendeley archive (about 15 extra minutes). The results are identical.
