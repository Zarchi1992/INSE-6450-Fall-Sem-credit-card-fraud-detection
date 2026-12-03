# Credit Card Fraud Detection System

**INSE 6450 – Fall 2026 **


GitHub: [(https://github.com/Zarchi1992/INSE-6450-Fall-Sem-credit-card-fraud-detection)]

Demo link: https://claude.ai/artifact/XepK5TFatAAQDLQXtpM2WH#queue-view

---

## Project Overview

This project uses an autoencoder to rank credit card transactions by reconstruction error so a fraud analyst can review the highest-scoring cases. Isolation Forest is the comparison model. The score is a measure of unusual behaviour. The binary label tracks the actual outcome and supports evaluation and simulated analyst feedback.

Fraud is rare in this dataset, so the experiments emphasize average precision (reported as PR-AUC), precision, F1, and Recall@1%. Recall@1% measures fraud caught in the highest-scoring 1% of transactions. The alert rate at the fixed validation cutoff is reported separately.

## Dataset

| Item | Details |
|---|---|
| Name | Credit Card Transactions Fraud Detection Dataset |
| Source | [Kaggle (kartik2112/fraud-detection)](https://www.kaggle.com/datasets/kartik2112/fraud-detection) |
| Type | Simulated transactions generated with the Sparkov tool |
| Period | 1 Jan 2019 – 31 Dec 2020 |
| Train file | `fraudTrain.csv` (≈ 1.3M transactions, Jan 2019 – Jun 2020) |
| Test file | `fraudTest.csv` (≈ 556K transactions, Jun – Dec 2020) |
| Target | `is_fraud` |

### Key fields

- **Transaction:** timestamp, amount (`amt`), merchant, merchant category, transaction ID
- **Customer:** card number, gender, job, date of birth, address, city population, coordinates
- **Merchant location:** `merch_lat`, `merch_long`
- **Label:** `is_fraud`

---

---

## Data Processing Pipeline

1. **Load** raw train and test CSV files
2. **Clean:** parse timestamps and dates of birth, remove duplicate transactions, check missing values
3. **Engineer features** 
4. **Encode** merchant category using one-hot encoding fit on the training set only
5. **Save** processed datasets and EDA figures

Download the [Credit Card Transactions Fraud Detection Dataset](https://www.kaggle.com/datasets/kartik2112/fraud-detection) by Kartik Shenoy. It contains simulated Sparkov transactions.

| File | Transactions | Use |
|---|---:|---|
| `fraudTrain.csv` | 1,296,675 | Historical training and chronological validation |
| `fraudTest.csv` | 555,719 | Later test transactions and simulated update/evaluation windows |

The key fields include timestamps, transaction amounts, merchant categories, card identifiers, customer and merchant coordinates, and `is_fraud` (0 for legitimate, 1 for fraud). Preprocessing parses dates, checks missing values and duplicates, constructs features from prior card activity, and fits feature transforms using training data. Keep the two raw CSVs local.

## Setup and run

From the repository root, use the same Python environment for package installation and the Jupyter kernel.

```bash
python -m pip install numpy pandas scikit-learn matplotlib seaborn imbalanced-learn jupyterlab joblib psutil kagglehub torch
cd notebook
python -m jupyterlab
```

## Notebook pipeline

| Stage | Notebook | What it does |
|---|---|---|
| Milestone 1 | [Data exploration](notebook/01_data_exploration_161026.ipynb) | Checks class imbalance and data quality, prepares features, and saves processed data and figures. |
| Milestone 2 | [Model training](notebook/02_model_training.ipynb) | Trains the autoencoder and Isolation Forest, runs ablations, and reports accuracy and efficiency metrics. |
| Milestone 3 | [Stress tests](notebook/Milestone3_stress_tests.ipynb) | Tests corrupted inputs, missing feature groups, out-of-distribution transactions, and changing fraud prevalence. |
| Milestone 3 | [Robustness evaluation](notebook/Milestone3_robustness_test.ipynb) | Evaluates the denoising ensemble and input sanitization under controlled perturbations. |
| Milestone 4 | [Experience replay and continual learning](notebook/Milestone4_Experience_Replay_Continual_learning.ipynb) | Simulates drift across chronological windows and compares a frozen model, recent-only fine-tuning, and experience replay. |
| Milestone 4 | [Human-in-the-loop simulation](notebook/Milestone_4_Human_in_the_loop.ipynb) | Uses simulated analyst labels in the known-anomaly experiment and evaluates the updated ensemble. |

---


## Repository Structure

```
credit-card-fraud-detection-project/
├── README.md
├── requirements.txt
├── .gitignore
├── data/
│   ├── README.md                
│   ├── raw/                     
│   └── processed/               
├── notebooks/
│   └── 01_data_exploration.ipynb
│   └── 02_Model_training.ipynb
│   └── 03_Robustness_test.ipynb
│   └── 04_Experience_Replay.ipynb
│   └── 04_Human_in_the_loop.ipynb
└── outputs/
    └── figures/
        ├── class_distribution.png
        └── correlation_heatmap.png
```

**Outputs**

- `data/processed/train_processed.csv`, `data/processed/test_processed.csv`
- `outputs/figures/*.png`

---

### Monitoring, active learning, and end-to-end demo

The stress tests include temporal drift evaluation, and the replay notebook implements controlled drift and model adaptation. 

The separate classroom demo follows **load → score → detect drift → query a simulated analyst → update → validate**. 

Demo file can be checked under main branch --> fraud-alert-console.html.html

## Outputs

Paths below are relative to the working directory, which is `notebook/` for the setup above.

| Path | Contents |
|---|---|
| `data/processed/` | Processed training and test CSVs from the exploration notebook |
| `outputs/results/` | Training and stress-test metrics, plus HITL summaries and noise results |
| `outputs/figures/` | EDA, model comparison, and stress-test figures |
| `outputs/models/` | Saved checkpoints and model artifacts |
| `outputs/question4/` | Replay before/after metrics, update efficiency, and trajectory plots |

The repository already includes [the class distribution](output/class_distribution.png), [learning curves](output/learning_curves.png), [the test precision–recall curve](output/test_pr_curve.png), and [stress-test results](Stress%20tests/outputs/figures/stress_tests_summary.csv).

## Reproducibility

Use the original chronological data split, the seed settings recorded in each notebook, and the same Python and dependency versions when comparing runs. The exploration and baseline training notebooks use seed 42, the replay section uses seed 2026, and the HITL notebook defaults to seeds 42, 43, and 44. Latency depends on hardware and batch size.

## Citation

Dataset: Shenoy, K. *Credit Card Transactions Fraud Detection Dataset*. Kaggle.
https://www.kaggle.com/datasets/kartik2112/fraud-detection

[1] P. Vincent, H. Larochelle, Y. Bengio, and P.-A. Manzagol, “Extracting and composing robust features with denoising autoencoders,” in Proc. ICML, 2008, pp. 1096–1103. 

[2] A. Dal Pozzolo, G. Boracchi, O. Caelen, C. Alippi, and G. Bontempi, “Credit card fraud detection: A realistic modeling and a novel learning strategy,” IEEE Trans. Neural Netw. Learn. Syst., vol. 29, no. 8, pp. 3784–3797, 2018. 

[3] B. Settles, “Active learning literature survey,” Univ. of Wisconsin–Madison, Comput. Sci. Tech. Rep. 1648, 2009. 

[4] L. Ruff et al., “Deep semi-supervised anomaly detection,” in Proc. ICLR, 2020. 


---

