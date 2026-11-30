# ISE 518 – Group 6: Bearing RUL Prediction and Maintenance Decision Support

[![Open In Colab](https://colab.research.google.com/assets/colab-badge.svg)](https://colab.research.google.com/github/ise518kfupmer/ISE518-Group6-Bearing-RUL/blob/main/ISE518_Final_Project_Group6.ipynb)

**Course:** ISE 518 Data Analytics for Reliability and Maintenance (KFUPM) – Dr. Alaa Khamis
**Team:** Abdulaziz Alsaqer · Abdulkarim Musse · Ali Alabdrabareda · Mohammed Almatowa

## Final project notebook
`ISE518_Final_Project_Group6.ipynb` – the complete project:
1. problem characterization;
2. literature review;
3. data loading from URL;
4. exploration and preparation;
5. leakage-free evaluation protocol;
6. Random Forest RUL model with parameter experiments;
7. comparative approaches (GPR, XGBoost, KNN, decision tree, linear regression, exponential degradation model, classifiers, statistical forecasting);
8. evaluation;
9. prescriptive analytics (acceleration factor, optimal replacement, PuLP schedule);
10. dashboard;
11. engineering recommendations;
12. summary;
13. AI-use reflection;
14. references.

## How to run (no manual steps)
1. Click **Open in Colab** above.
2. `Runtime → Run all` (≈ 2–3 minutes).
   * The first code cell installs `pulp<3` (and `xgboost` if missing) automatically.
   * The data are read directly from public URLs. No download, upload, Drive mounting or credentials are needed.

## Data
* **Original dataset:** KAIST *Ball Bearing Vibration and Temperature Run-to-Failure Dataset*, Mendeley Data v6, DOI [10.17632/5hcdd3tdvb.6](https://data.mendeley.com/datasets/5hcdd3tdvb/6), CC BY 4.0 (129 hourly CSV files, ≈ 4.3 GB).
* `data/kaist_hourly_features.parquet` and `data/kaist_raw_hour0.parquet` are produced from the original files by the loading code in the notebook (Section 3). They are read by default (`DATA_SOURCE = 'github'`) for speed.
* To rebuild everything from the original Mendeley archive, set `DATA_SOURCE = 'url'` in Section 3.2 (≈ 15 extra minutes). The results are identical.

## Other files
* `ISE518_A3_Group6.ipynb` – Assignment 3 (exploratory data analysis).
