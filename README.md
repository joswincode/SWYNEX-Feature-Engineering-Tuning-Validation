# RFM Customer Segmentation: Feature Engineering, Tuning & Validation

**Internship Task 3 — SWYNEX Technologies**  
Feature ablation, preprocessing/hyperparameter tuning, split validation, and stability checks on 5,852 RFM customer profiles (**Online Retail II**).

## Key Findings
- **Feature Ablation:** Adding derived/collinear columns (`RFM_Plus_AOV_Prod` Silhouette `0.2498`, `RFM_Plus_Ratios` `0.2320`) degraded separation; keeping `Base_RFM_3` (`Recency`, `Frequency`, `Monetary`) preserved cluster boundaries.
- **70 / 10 / 20 Validation & Tuning:** Selected **`YeoJohnson` + `K=4`** on validation (Silhouette `0.3950`, DBI `0.8874`, CHI `609.25`), holding up on the 20% test split (Silhouette `0.3828`, DBI `0.8948`, CHI `1,151.18`).
- **Stability & GMM Check:** 20-run 80% bootstrap ARI reached **`0.9780` (±`0.0176`)**. GMM favored `full` covariance at `K=6` (BIC `8,808.0`), so K-Means remains the cleaner 4-tier segmentation model.

## Comparison vs. Task 2 Baseline
| Metric | Task 2 Baseline (`Base_RFM_3`, K=4) | Task 3 Ablated (`YeoJohnson`, K=4) | Delta |
| :--- | :---: | :---: | :---: |
| **Silhouette (↑)** | `0.3709` | `0.3832` | `+0.0123` |
| **Davies-Bouldin (↓)** | `0.9247` | `0.9054` | `-0.0193` |
| **Calinski-Harabasz (↑)** | `5,336.86` | `5,644.77` | `+307.91` |

## Files
- `03_RFM_Feature_Engineering_Tuning_Validation.ipynb`
- `01_task3_ablated_comparison.png`
- `rfm_customer_segments_v3.csv` (optional)
