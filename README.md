# 🔋 Machine Learning-Based Energy Consumption Prediction and Optimization

A machine learning project that predicts server power consumption from hardware, resource-utilization, and workload-related data. It also explores energy-aware workload allocation through simulation. Five regression models are compared, the selected XGBoost model is interpreted with SHAP, and four scheduling strategies are evaluated under CPU and RAM capacity limits.

---

## 📑 Table of Contents

- [Project Objectives](#-project-objectives)
- [Dataset](#-dataset)
- [Data Preparation](#-data-preparation)
- [Project Workflow](#-project-workflow)
- [Regression Models and Results](#-regression-models-and-results)
- [Model Explainability with SHAP](#-model-explainability-with-shap)
- [Energy-Aware Workload Scheduling](#-energy-aware-workload-scheduling)
- [Tools and Libraries](#-tools-and-libraries)
- [Environment Setup](#-environment-setup)
- [How to Run](#-how-to-run)
- [Main Findings](#-main-findings)
- [Limitations and Future Work](#-limitations-and-future-work)
- [License](#-license)

---

## 🎯 Project Objectives

The project aims to:

1. Explore server monitoring data and identify factors associated with power consumption.
2. Prepare hardware, resource-usage, workload, and time-based features for machine learning.
3. Train and compare different regression algorithms for server power prediction.
4. Select a model using validation performance and evaluate it on a separate, chronologically later test set.
5. Apply SHAP to explain which input features have the greatest influence on model predictions.
6. Simulate energy-aware workload placement and compare different scheduling approaches.
7. Examine predicted power, estimated energy consumption, and CPU/RAM capacity limits across workload conditions.

---

## 📊 Dataset

This project uses **`dataset2_combined.csv`**, a server-monitoring dataset containing hardware information, resource utilization, workload activity, timestamps, and power measurements.

- **Source:** [Zenodo — Dataset Record 10069402](https://zenodo.org/records/10069402)
- **File used:** `dataset2_combined.csv`
- **Sampling interval:** 10 minutes
- **File size:** Approximately 184.2 MB

The Zenodo record includes two combined CSV files. This notebook uses **`dataset2_combined.csv`**, not `dataset1_combined.csv`. Make sure to download or attach the correct file before running the notebook.

### Dataset at a Glance

| Item | Value |
|---|---:|
| Original records | 1,281,024 |
| Original columns | 13 |
| Original servers | 64 |
| Records after preprocessing | 1,103,432 |
| Servers after preprocessing | 63 |
| Recorded period | February 1, 2019 – June 20, 2019 |

### Prediction Target

The target variable is **`Power`**, which represents server power consumption in **Watts (W)**.

### Input Features

The model uses 16 predictor features:

| Feature group | Features |
|---|---|
| CPU and temperature | `CPU_Load`, `CPU1_Temperature`, `CPU2_Temperature`, `CPU_cores`, `CPU_cores_used` |
| Memory | `Ram`, `Ram_Used`, `RAM_Utilization_Percent` |
| Network and workload | `Network_RX`, `Network_TX`, `No_Of_Running_vms` |
| Time-based | `Time_of_Day_Sin`, `Time_of_Day_Cos`, `Day_of_Week_Sin`, `Day_of_Week_Cos` |
| Engineered CPU feature | `CPU_Core_Utilization_Percent` |

The `Series` and `Time` columns are kept for server identification and time tracking. They are not used as model input features.

---

## 🔧 Data Preparation

The notebook applies the following preparation steps:

1. Load the CSV file and inspect its structure, data types, missing values, duplicate rows, and power distribution.
2. Group repeated server-timestamp records and average their numerical values.
3. Remove rows where the target value, `Power`, is missing.
4. Generate cyclical features for the time of day and day of the week using sine and cosine transformations.
5. Calculate RAM utilization and CPU core utilization percentages.
6. Divide the records into training, validation, and test sets in chronological order.
7. Fill missing predictor values using each server's training-set median, using the overall training median when a server-specific value is unavailable.
8. Fit `StandardScaler` on the training data and use it to transform the validation and test data.

## Chronological Data Split

The split is performed using unique timestamps. This preserves the time sequence and prevents later observations from being randomly mixed into earlier datasets.

| Subset | Records | Share of timestamps |
|---|---:|---:|
| Training | 773,911 | 70% |
| Validation | 171,185 | 15% |
| Testing | 158,336 | 15% |
| **Total** | **1,103,432** | **100%** |

The training period ends on **May 11, 2019**. The validation period ends on **May 31, 2019**, and the test period comes after the validation period.

---

## 🧭 Project Workflow

```text
  PHASE 1: DATA PREPARATION
  ─────────────────────────────────────
       Server Monitoring Dataset
                  │
                  ▼
          Dataset Exploration
                  │
                  ▼
          Data Preprocessing
                  │
                  ▼
       Chronological Data Split
             (70/15/15)
                  │
                  ▼

  PHASE 2: MODEL DEVELOPMENT
  ─────────────────────────────────────
             Model Training
                  │
       ┌──────────┼───────────┐
       │          │           │
       ▼          ▼           ▼
   Linear     Decision     Random
 Regression    Tree        Forest
       │          │           │
       └──────────┼───────────┘
                  │
          ┌───────┴────────┐
          ▼                ▼
       XGBoost          MLP Regressor
          │                │
          └───────┬────────┘
                  ▼
        Validation Comparison
           (MAE, RMSE, R²)
                  │
                  ▼
         Selected Model: XGBoost
                  │
          ┌───────┴────────┐
          ▼                ▼
     Test Evaluation   SHAP Explainability
          │                │
          └───────┬────────┘
                  ▼

  PHASE 3: ENERGY OPTIMIZATION
  ─────────────────────────────────────
        Simulated VM Workloads
                  │
                  ▼
        Workload Allocation
                  │
       ┌──────────┼───────────┐
       ▼          ▼           ▼
   Existing    Round      First Fit
  Allocation   Robin      Decreasing
       │          │           │
       └──────────┼───────────┘
                  │
                  ▼
       XGBoost Energy-Aware
            Scheduling
                  │
                  ▼
       Scheduling Performance
              Comparison
                  │
                  ▼
       Energy & Resource Analysis
                  │
                  ▼
        CPU/RAM Constraint Checks
```
---

## 🤖 Regression Models and Results

Five regression algorithms are trained to predict `Power`:

1. Linear Regression
2. Decision Tree Regressor
3. Random Forest Regressor
4. XGBoost Regressor
5. MLP Regressor

### 📊 Validation Results

The following results are taken from the notebook's validation evaluation.

| Model | MAE (W) | RMSE (W) | R² Score |
|---|---:|---:|---:|
| Linear Regression | 25.3918 | 32.8998 | 0.9323 |
| Decision Tree Regressor | 19.8759 | 27.3307 | 0.9533 |
| Random Forest Regressor | 18.5198 | 25.6206 | 0.9589 |
| **XGBoost Regressor** | **17.1937** | **24.0886** | **0.9637** |
| MLP Regressor | 21.9755 | 31.0691 | 0.9396 |

XGBoost produced the lowest validation MAE and RMSE and the highest validation R² score. It was selected for the final test evaluation and the subsequent SHAP analysis.

### 🏆 XGBoost Test Performance

The selected model was evaluated on the held-out test set, which was not used during model training or validation.

| Metric | Validation | Test |
|---|---:|---:|
| MAE (W) | 17.1937 | **14.0525** |
| RMSE (W) | 24.0886 | **18.6391** |
| R² Score | 0.9637 | **0.9780** |

The test R² score of **0.9780** indicates that the model explains approximately **97.80%** of the variation in power consumption in the test set.

### XGBoost Parameters

The main XGBoost configuration used in the notebook is:

```python
XGBRegressor(
    n_estimators=300,
    max_depth=6,
    learning_rate=0.05,
    subsample=0.8,
    colsample_bytree=0.8,
    reg_lambda=1,
    objective="reg:squarederror",
    eval_metric="rmse",
    tree_method="hist",
    random_state=42,
    n_jobs=-1
)
```

---

## 🧠 Model Explainability with SHAP

**SHAP (SHapley Additive exPlanations)** is used to interpret the selected XGBoost model and understand how different input features contribute to its predictions.

The three features with the highest mean absolute SHAP values are:

| Rank | Feature | Mean Absolute SHAP Value |
|---:|---|---:|
| 1 | `CPU2_Temperature` | 55.17 |
| 2 | `CPU_Load` | 43.67 |
| 3 | `CPU1_Temperature` | 25.28 |

The notebook also generates a SHAP summary plot and a waterfall plot for an individual prediction. These visualizations help explain the overall feature influence and the contribution of features to a single prediction.

---

## ⚙️ Energy-Aware Workload Scheduling

After training the power prediction model, the project explores workload allocation through a simulation involving **659 VM-equivalent workloads** and **56 available servers**.

Four scheduling strategies are evaluated:

- **Existing Allocation** — the baseline allocation.
- **Round Robin** — distributes workloads in a rotating order.
- **First Fit Decreasing (FFD)** — places workloads in decreasing order while checking available capacity.
- **XGBoost Energy-Aware Scheduling** — uses predicted power as part of the allocation process.

The simulation applies maximum CPU and RAM utilization limits of **80%**.

### 🔍 High-Workload Scheduling Comparison

| Strategy | Active Servers | Inactive Servers | Predicted Power (W) |
|---|---:|---:|---:|
| Existing Allocation | 46 | 10 | 31,575.578 |
| Round Robin | 56 | 0 | 31,655.471 |
| First Fit Decreasing | 25 | 31 | 31,173.938 |
| **XGBoost Energy-Aware** | **53** | **3** | **30,985.104** |

### 🔋 Estimated Energy: High Workload

Energy is estimated from predicted power over the dataset's **10-minute sampling interval**.

| Strategy | Estimated Energy (Wh) | Estimated Change vs. Baseline |
|---|---:|---:|
| Existing Allocation | 5,262.596 | 0.000% |
| Round Robin | 5,275.912 | -0.253% |
| First Fit Decreasing | 5,195.656 | 1.272% reduction |
| **XGBoost Energy-Aware** | **5,164.184** | **1.870% reduction** |

For the high-workload scenario, XGBoost Energy-Aware Scheduling gives the lowest estimated energy use. This is an estimated reduction of **98.412 Wh (1.870%)** compared with the model-predicted Existing Allocation baseline.

### 📈 Different Workload Conditions

The notebook evaluates three hypothetical workload levels by scaling the CPU and RAM demands of the 659 workloads:

| Scenario | Workload Demand |
|---|---:|
| Low | 50% |
| Medium | 75% |
| High | 100% |

Estimated energy changes against the corresponding Existing Allocation baseline are:

| Workload Level | Round Robin | First Fit Decreasing | XGBoost Energy-Aware |
|---|---:|---:|---:|
| Low | -0.137% | 0.919% reduction | **1.028% reduction** |
| Medium | -0.173% | 1.210% reduction | **1.620% reduction** |
| High | -0.253% | 1.272% reduction | **1.870% reduction** |

All four strategies successfully allocated the 659 workloads in all three scenarios. The simulation reported **zero CPU capacity violations, zero RAM capacity violations, and zero duplicate assignments**.

> **Important:** These energy values are model-based estimates from a scheduling simulation. They are not measurements of electricity consumed by physical servers.

---

## 🧰 Tools and Libraries

The project uses the following tools and Python libraries:

- Python
- Jupyter Notebook / Kaggle Notebook
- Pandas
- NumPy
- Matplotlib
- Seaborn
- Scikit-learn
- XGBoost
- SHAP

---

## ⚙️ Environment Setup

### 1. Get the Dataset

Download **`dataset2_combined.csv`** from the [Zenodo dataset record](https://zenodo.org/records/10069402).

The notebook searches the Kaggle input directory for a file with this exact name:

```text
dataset2_combined.csv
```

For Kaggle, upload the file as a Kaggle dataset or attach the dataset to the notebook. Confirm that the CSV is available under `/kaggle/input/` before running the cells.

For local execution, download the same CSV file and update the notebook's data-loading path to the location where the file is stored.

### 2. Install Dependencies

Install the main packages with pip:

```bash
pip install pandas numpy matplotlib seaborn scikit-learn xgboost shap
```

---

## ▶️ How to Run

1. Clone or download this repository.
2. Open the notebook in Jupyter Notebook, JupyterLab, or Kaggle Notebook.
3. Download and attach **`dataset2_combined.csv`** as described above.
4. Check the dataset path. Update it when running outside Kaggle.
5. Run the notebook cells in order, starting with dataset exploration and ending with the scheduling analysis.

---

## 📌 Main Findings

1. The processed dataset contains **1,103,432 records** from **63 servers**.
2. The prediction model uses **16 input features** related to CPU, temperature, memory, network activity, workload, and time.
3. XGBoost achieved the strongest validation performance among the five regression models.
4. On the test set, XGBoost achieved an **R² score of 0.9780**, an **MAE of 14.0525 W**, and an **RMSE of 18.6391 W**.
5. SHAP ranked `CPU2_Temperature`, `CPU_Load`, and `CPU1_Temperature` as the three most influential features.
6. In the simulation, XGBoost Energy-Aware Scheduling achieved the lowest estimated energy use across the low, medium, and high workload conditions.
7. Each scheduling strategy allocated all 659 workloads without exceeding the defined 80% CPU and RAM capacity limits.

---

## ⚠️ Limitations and Future Work

The workload experiments use simulated VM-equivalent workloads based on estimated average CPU and RAM requirements. The dataset does not contain individual VM workload measurements. During simulated reallocation, some values, such as CPU load and temperature, were kept at their observed levels instead of being recalculated using a separately validated server-behavior model.

Energy consumption was estimated from predicted power over a 10-minute interval. Physical server power states, migration overhead, response time, throughput, and Service Level Agreement (SLA) performance were not measured. Therefore, the reported energy reductions should be interpreted as **simulation-based estimates**, not guaranteed real-world savings.

Possible next steps include:

- Test additional regression algorithms and feature-selection approaches.
- Improve the workload placement strategy and its power-estimation feedback.
- Include migration overhead and server state changes in the simulation.
- Evaluate response time, throughput, and SLA-related constraints.
- Validate the scheduling results using real server workloads and measured energy consumption.

---

## 📜 License

This project is licensed under the [MIT License](./LICENSE).

---

## ✉️ Contact

For questions, suggestions, or project-related discussions, feel free to contact:

**Email:** [abdullahasan220618@gmail.com](mailto:abdullahasan220618@gmail.com)
